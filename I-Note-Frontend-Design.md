# I-Note Frontend Design

> Personal reference for interviews and presentations — covers architecture, authentication, security, editor design, and the decisions behind the I-Note collaborative note-taking web client.

---

## Table of Contents

1. [Tech Stack](#tech-stack)
2. [Architecture](#architecture)
3. [Authentication & Session Design](#authentication--session-design)
4. [Security Design](#security-design)
5. [API Layer](#api-layer)
6. [Rich Text Editing & Autosave](#rich-text-editing--autosave)
7. [Sharing & Permissions](#sharing--permissions)
8. [State Management](#state-management)
9. [Performance & UX](#performance--ux)
10. [Error Handling](#error-handling)
11. [Configuration & Environment](#configuration--environment)
12. [CI/CD (GitHub Actions)](#cicd-github-actions)
13. [Known Gaps & Trade-offs](#known-gaps--trade-offs)

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Language | TypeScript 5.9 (`strict`, `noUnusedLocals`, `noUnusedParameters`) |
| UI | React 19 |
| Build | Vite (rolldown-vite 7.2.5) |
| Routing | React Router 7 (`BrowserRouter`) |
| Styling | Tailwind CSS 4 (via `@tailwindcss/vite`) |
| Editor | Tiptap 3 (ProseMirror) + `tiptap-markdown` |
| State | React Context (auth) + local state + custom hooks |
| Lint | ESLint 9 + typescript-eslint + react-hooks + react-refresh |

No Redux/Zustand, no data-fetching library, no component library. The app has one global concern (who is logged in), so the tooling is kept to what that actually needs.

---

## Architecture

### Pattern: Layered, Hook-Driven

```
Page → Feature components → Hooks → api/ (request helper) → REST API
```

- **Pages** compose the screen and own cross-panel state (e.g. the selected note, the active filter)
- **Feature components** render one domain concern (`NoteListPanel`, `NoteDetailPanel`, `ShareNoteDialog`, `SharedUsersButton`)
- **Hooks** own all side effects — fetching, mutating, timers. Components stay declarative
- **`api/`** is the only layer that knows URLs, HTTP methods and headers
- **`types/`** holds an interface for every request and response shape

### Folder Structure

```
src/
├── api/         - auth.ts, notes.ts, shares.ts + client.ts (shared request helper)
├── components/  - ConfirmDialog, ToolbarButton, FullScreenLoader, ProtectedRoute, icons
├── features/
│   ├── auth/    - LoginForm, SignupForm
│   └── notes/   - NoteListPanel, NoteDetailPanel, ShareNoteDialog, SharedUsersButton
├── hooks/       - useNotes, useNote, useReceivedShares, useAutosaveNote,
│                  useShareNote, useSharedUsers, useUpdateSharePermissions, useUnshareUsers
├── pages/       - LandingPage, LoginPage, SignupPage, NotesPage
├── store/       - AuthContext (provider) + auth-context (context object/types)
├── types/       - auth.ts, notes.ts, shares.ts
└── utils/       - jwt.ts, date.ts
```

**Key design principle:** UI components never call `fetch`. They call a hook; the hook calls an `api/` function; the `api/` function calls `request()`. Swapping the transport or changing an endpoint touches one layer.

### Code Quality Rules

- No `any`, no `@ts-ignore` without a documented reason
- No dead code — unused imports/variables fail the build (`noUnusedLocals`)
- Shared UI (`ConfirmDialog`, `ToolbarButton`, icons) is prop-driven and reused rather than copied
- Logic with side effects lives in hooks, not components

---

## Authentication & Session Design

The frontend is the other half of the backend's JWT + rotating refresh-token scheme. The interesting problem is **where each token lives**.

### Where tokens live

| Token | Lifetime | Storage | Why |
|-------|----------|---------|-----|
| Access token (JWT) | 15 min | **JavaScript memory only** (`AuthContext` state) | Never touches `localStorage`/`sessionStorage`, so an XSS payload can't read it out of storage |
| Refresh token | 7 days | **HttpOnly cookie**, set by the backend | Script can't read it at all. The frontend never sees, copies or stores it |

### Flow

```
1. Login
   POST /api/users/login → body: { token }, Set-Cookie: refreshToken (HttpOnly)
   → token goes into AuthContext state

2. Every protected request
   → the hook passes the in-memory token to the api function
   → request() sends Authorization: Bearer <token>

3. Page reload (F5)
   → memory is wiped, so state starts logged out and `initializing = true`
   → AuthProvider fires ONE POST /api/users/refresh (cookie rides along)
   → success: new JWT in memory, `initializing = false`, user stays on /notes
   → failure: stays logged out, ProtectedRoute redirects to /login

4. Logout
   → state cleared immediately (UI reacts instantly)
   → POST /api/users/logout, fire-and-forget: backend revokes the token
     and sends Max-Age=0 so the cookie can't silently re-auth on next reload
```

### The `initializing` flag

Without it, a reload on `/notes` would render for one frame as "not authenticated" and `ProtectedRoute` would bounce the user to `/login` before the refresh finished. While `initializing` is true, `ProtectedRoute`, `LoginPage` and `LandingPage` render `<FullScreenLoader />` instead of making a redirect decision.

### StrictMode-safe bootstrap

The refresh token **rotates** on every use, and the backend treats reuse of an already-rotated token as theft and revokes every session for that user. React StrictMode double-invokes effects in dev, which would fire two concurrent `/refresh` calls and trip exactly that defence, logging the developer out on every reload.

Fix: the bootstrap promise is memoised at module scope, so both effect runs await the same single request.

```ts
let bootstrapPromise: Promise<string | null> | null = null;
function bootstrapRefresh() {
  if (!bootstrapPromise) bootstrapPromise = refresh().then(...).catch(() => null);
  return bootstrapPromise;
}
```

### Username from the JWT

`/refresh` returns only a token, not a username. `utils/jwt.ts` decodes the `sub` claim client-side **without verifying the signature**. That is safe because the value is display-only (the header shows who is logged in) — every real authorization decision is made by the backend against the `Authorization` header. The frontend never treats a decoded claim as a permission.

---

## Security Design

### XSS

- `dangerouslySetInnerHTML` is banned. All user content renders through React (escaped) or through the Tiptap/ProseMirror editor (schema-validated, not raw HTML)
- The stored note format can contain a raw `<u>` tag (see [Rich Text Editing](#rich-text-editing--autosave)). That's safe **only because** the sole consumer of `content` is the Tiptap editor. If a read-only preview is ever built, it must use a safe markdown renderer or Tiptap in read-only mode — never HTML injection
- Because XSS is the main threat to a browser-held token, the two tokens are split as above: the long-lived one is unreadable to script; the readable one is short-lived and in memory

### CSRF

The refresh cookie is the only credential that rides along automatically. Mitigations:

- Cookie is scoped to `/api/users` (only the refresh/logout endpoints ever receive it)
- `SameSite=Lax` in dev; `SameSite=None; Secure` in prod (needed for a cross-site frontend), set by the backend
- The cookie can only mint a new access token; it cannot authorize a note mutation on its own. Note endpoints require the `Authorization` header, which a cross-site request cannot attach

### CORS

How CORS applies depends on how the frontend is served:

- **Vite dev server (`localhost:5173` → `localhost:8080`):** cross-origin. `request()` sends `credentials: 'include'` on every call so the refresh cookie rides along, which only works because the backend lists the exact frontend origin in `cors.allowed-origins` (`http://localhost:5173` in dev). No wildcard.
- **Docker image (Nginx):** same-origin. Nginx serves the bundle *and* reverse-proxies `/api`, so the browser only ever talks to one origin and there's no preflight (see Docker image below). `credentials: 'include'` is harmless here. The backend still has its allow-list (`${CORS_ALLOWED_ORIGINS}` in prod) as a second line of defence.

### Client checks are UX, not security

Several gates exist purely for usability, and the backend independently enforces each one:

| Client behaviour | Server enforcement |
|------------------|-------------------|
| Editor is read-only for `READ` shares; toolbar hidden | `assertHasWritePermission` → 403 |
| Delete/Share context menu only for owned notes | `assertIsOwner` → 403 |
| "Shared to users" button only for owned notes | Owner-only endpoint |

A user who bypasses the UI (devtools, curl) is rejected server-side, and the rejection surfaces through the normal error banner.

### Secrets

No API keys, tokens or URLs in source. The only environment value is `VITE_API_BASE_URL`, kept in the gitignored `.env.local`. Since `VITE_*` values are compiled into the public bundle, nothing secret may ever go in one.

---

## API Layer

### One request helper

Every call goes through `request<T>(method, path, body?, token?)` in `api/client.ts`:

- Builds the URL from `VITE_API_BASE_URL`
- Attaches `Authorization: Bearer <token>` when a token is passed
- Always sends `credentials: 'include'`
- Returns the parsed JSON body

Resource modules (`notes.ts`, `shares.ts`, `auth.ts`) are thin typed wrappers: one function per endpoint, taking `token` explicitly.

### Why the token is passed explicitly

The token comes from `useAuth()` in hooks and is passed down as an argument. This keeps the `api/` layer pure and stateless (no hidden global, trivially testable) at the cost of threading `token` through every call. See [Known Gaps](#known-gaps--trade-offs) for the trade-off this creates.

### Typed response envelope

The backend returns a consistent envelope with a `responseOutcome`. Success responses add data fields; errors add `message` and optionally `fieldErrors`. Each response has an interface in `src/types/`, and hooks branch on `responseOutcome === 'SUCCESS'` before narrowing to the success shape:

```ts
const res = await getAllNotes(token, page, PAGE_SIZE);
if (res.responseOutcome === 'SUCCESS') {
  const success = res as GetAllNoteResponse;   // narrowed here, once
} else {
  setError((res as ErrorResponse).message ?? 'Failed to load notes.');
}
```

The backend's `message` is shown verbatim (e.g. "User not found: bob"), so error copy has a single source of truth.

### Pagination

`useNotes` and `useReceivedShares` fetch 20 at a time and expose `loadMore` / `hasMore`, driven by the backend's `page` / `totalPages`. The list panel shows a "Load more" button while more pages exist.

---

## Rich Text Editing & Autosave

### One document, first line is the title

The backend stores `title` and `content` as separate columns, but the editing experience is a single Tiptap document:

- The **first line is always a Heading 1** and doubles as the title
- Everything after it is the body

```
load:  { title, content } → "# {title}\n\n{content}" → editor
save:  editor → markdown → split at first newline → { noteTitle, noteContent }
```

**Why:** the user gets one continuous writing surface with no separate title input, while the backend keeps a clean `title` column that the list view can read without parsing markdown.

### Markdown as the storage format

Content is serialized to Markdown via `tiptap-markdown` rather than stored as ProseMirror JSON or HTML. Markdown is compact, human-readable in the database, and not tied to Tiptap's schema version. The toolbar is deliberately limited to Bold / Italic / Underline / Strikethrough; block-level nodes (lists, blockquote, code block, links, horizontal rule) are disabled in `StarterKit.configure(...)`, so the editor can't produce content the rest of the app doesn't expect.

Underline has no Markdown syntax, so `tiptap-markdown` round-trips it as an inline `<u>` tag. That's the one place raw HTML enters the stored string — see [Security Design](#security-design) for why it's safe.

### Autosave

`useAutosaveNote` owns the editor and the save loop:

- **Debounced 1s** after the last keystroke (`AUTOSAVE_DELAY_MS`) — one request per pause, not one per key
- **Flushed immediately** when switching notes or unmounting, so a quick switch never drops the last edit
- Pending edits live in a ref (`pendingRef`), not state, so keystrokes don't cause re-renders
- `onSaved` is held in a ref so a changing callback doesn't retrigger the effect
- Sends **both** `noteTitle` and `noteContent` every time — the backend's update query overwrites both columns, so omitting one would null it out
- Save status (`saving` / `saveError` / `lastSavedAt`) drives a "Saved" toast and an error banner

### Editor ownership lives in the page

`useAutosaveNote` is called in `NotesPage`, not inside `NoteDetailPanel`. The formatting toolbar lives in the page header, while the editor is rendered in the detail panel; both need the *same* Tiptap `editor` instance. Lifting the hook one level up lets both consume it via props with no context or ref gymnastics.

### Read-only shares

The editor's `editable` flag is `note !== null && permission === 'WRITE'`. A `READ` share renders `contenteditable="false"`, the toolbar disappears, and the byline appends "· Read only" — the one visual cue explaining why typing does nothing.

---

## Sharing & Permissions

### Two id spaces, one list

The list can show notes you own and notes shared to you. They're different resources with different ids:

```ts
interface NoteListItem {
  id: number;                 // note id (own) OR shared-note record id (shared)
  kind: 'own' | 'shared';
  note: NoteDto;              // always carries the underlying note (note.id)
}
type SelectedNoteRef = Pick<NoteListItem, 'id' | 'kind'>;
```

`GET/PATCH /api/shares/{id}` expects the *share record's* id, not the note's. Carrying `kind` alongside `id` means `useNote` and `useAutosaveNote` route to the right endpoint with a simple branch, and it's impossible to accidentally send a note id to a share endpoint.

### Filtering

A `NoteFilter` (`'MY' | 'SHARED' | 'ALL'`) lives in `NotesPage`, defaulting to `'MY'`. Both source lists are fetched on mount by independent hooks; a `useMemo` picks or merges them per filter (`ALL` concatenates and re-sorts by `dateModified` descending).

**Why fetch both up front:** it's simpler than fetch-on-switch, switching filters is instant, and the shared list is expected to stay small.

### Sharing UI

- **Right-click** a note (desktop) or tap its **"⋯" button** (touch) → menu with "Share note" / "Delete note" (owner-only; shared notes have neither)
- **`ShareNoteDialog`** — username + permission, sets permission at creation time
- **`SharedUsersButton`** — popover listing who a note is shared with, refetched fresh each time it opens (no cache to invalidate)

### Batched, all-or-nothing edits

In the "Shared with" popover, permission changes and removals are staged locally and only committed on **Save**:

- `overrides: Record<username, Permission>` — pending permission edits
- `removed: Set<string>` — pending removals
- `isDirty` enables **Save** and **Undo**; Undo clears both, and the list re-derives from the still-unchanged server data (no refetch)

Save fires both operations in parallel — `PATCH /api/shares/permissions` and `DELETE /api/shares/unshare` — so a mixed batch costs **two requests total, not N+1**. Each endpoint applies its whole batch in one backend transaction. On any failure, local edits are kept so the user can retry without losing work.

**Why stage locally instead of saving on each click:** removing access is destructive. A confirm step plus an Undo lets users correct a mistake before it hits the server.

### Deletion & creation

Destructive/creating actions go through the reusable `ConfirmDialog` (`role="alertdialog"`, Escape/backdrop to cancel, confirm auto-focused, destructive variant, `loading`/`error` props). A dashed "Add a new note here +" placeholder row sits pinned above the list for `MY`/`ALL` filters and is hidden for `SHARED`, where creating makes no sense.

---

## State Management

| Kind of state | Where it lives | Why |
|---------------|----------------|-----|
| Auth (token, username, `initializing`) | `AuthContext` | Genuinely global; needed by routing and every hook |
| Server data (notes, shares, shared users) | Per-resource custom hooks | Each hook owns its loading/error/pagination; nothing else needs the raw fetch |
| Cross-panel UI (selected note, filter, list width) | `NotesPage` `useState` | Shared by exactly two sibling panels, so lifting to their parent is enough |
| Ephemeral UI (open menus, dialog form fields, popover edits) | Local `useState` in the component | Dies with the component; dialogs unmount when closed so form state resets for free |

The rule: put state at the lowest component that needs it, and reach for global state only when auth demands it.

### Render-time resets over effects

Where a piece of state must reset when a prop changes (e.g. the shared-users popover on note switch), the code uses the "compare previous prop during render" pattern instead of `useEffect` + `setState`, avoiding an extra render pass with stale UI.

---

## Performance & UX

### In-place list sync

After a successful autosave, the sidebar list is patched locally (`patchNoteInList` / `patchSharedNoteInList`): update the title and `dateModified`, move the note to the top. This mirrors the backend's `dateModified`-desc sort with **zero extra requests** — no refetch of the list on every save.

Deletes and creates likewise update list state directly rather than refetching.

### Debounce + refs

Autosave debounces at 1s and stores pending edits in refs, so typing triggers no React re-renders for persistence purposes and no request storms.

### Independent panel scrolling

`NotesPage`'s root is `h-screen overflow-hidden` and both panels are `min-h-0 overflow-y-auto`. **Both are required:** flex/grid children default to `min-height: auto`, so without `min-h-0` a panel's content pushes its row taller than the container instead of scrolling internally, and the whole page scrolls with it. `min-h-screen` alone reintroduces the bug.

### Resizable list panel

Dragging the divider updates a `listWidth` (clamped 240–560px), applied via a CSS custom property (`--list-width`) consumed by an arbitrary-value Tailwind class (`md:grid-cols-[var(--list-width)_auto_1fr]`). Using a variable keeps the `md:` breakpoint in charge: on mobile the panels stack and the separator is hidden, ignoring the width entirely.

### Motion & feedback

Every async action shows a loading indicator, every list has an empty state, and state changes use CSS transitions/keyframes (`card-in`, `toast-in`) so nothing snaps in abruptly. Semantic HTML with `aria-*` labels and keyboard support (Escape closes dialogs/menus/popovers).

---

## Error Handling

- Every API call is wrapped in `try/catch`; **no silent failures**
- Non-`SUCCESS` outcomes show the backend's `message` verbatim (mapped from `responseOutcome`)
- Network failures (offline, timeout) show a distinct "Network error. Please check your connection…" message
- Field-level errors (`fieldErrors`) map onto their form fields
- Hooks return `{ ok, error? }` from mutations (`addNote`, `deleteNote`) so the calling component can drive a dialog's `loading`/`error` props without hook-level state
- Stale-response guards: `useNote` uses a cancellation flag so a slow response for a previously selected note can't overwrite the current one

---

## Configuration & Environment

| Variable | Required | Description |
|----------|----------|-------------|
| `VITE_API_BASE_URL` | Dev only | Backend base URL, e.g. `http://localhost:8080`. Leave empty in the Docker build so the bundle calls relative `/api/...` URLs |
| `BACKEND_URL` | Docker runtime | Upstream Nginx proxies `/api/` to (default `http://app:8080`, the backend's compose service). Read at container start, not build time |

- Dev: set `VITE_API_BASE_URL` in `.env.local` (gitignored)
- Prod: `VITE_*` values are compiled into the bundle (so they must be public information). The Docker image leaves it empty on purpose; `.dockerignore` excludes `.env*` so a local `.env.local` can't leak `localhost:8080` into the image

### Build & hosting

- `npm run build` runs `tsc -b` then `vite build`, so **type errors fail the build**
- Output is a static bundle in `dist/`, deployable to any static host
- `BrowserRouter` uses real paths, so the host needs an `index.html` fallback or a refresh on `/notes` will 404
- In production the backend must allow the frontend origin via `CORS_ALLOWED_ORIGINS`, and (for a cross-site frontend) send the refresh cookie as `Secure; SameSite=None`

### Docker image

The frontend ships as a container, built by a multi-stage `Dockerfile`:

1. **Build stage** (`node:20-alpine`) — `npm ci` in its own layer (cached until the lockfile changes), then `npm run build`
2. **Serve stage** (`nginxinc/nginx-unprivileged`) — only `dist/` is copied over; no Node, no source, no `node_modules`. Runs as non-root on port 8080

`nginx/default.conf.template` is rendered by the image's entrypoint (`envsubst`) at container start:

- **Reverse proxy `/api/` → `${BACKEND_URL}`.** Frontend and API share one origin, so there's no CORS preflight, and the refresh cookie is first-party (works with `SameSite=Lax`/`Strict`). One image runs in any environment — the backend address is runtime config, not baked into the JS. Forwards `X-Forwarded-For`, which the backend's rate limiter reads
- **`Host` keeps the port.** The proxy forwards `Host: $http_host` (e.g. `localhost:3000`), not `$host` (which drops the port). Spring compares the request's host:port to the browser's `Origin`; if they differ it runs its CORS check, and the dev allow-list only has `:5173`, so every API call through a container on port 3000 failed with 403 `Invalid CORS request`. Port 80 hides the bug because it's the default
- **Lazy DNS for the upstream.** `proxy_pass` uses a variable plus `resolver` (the container's own DNS, via `NGINX_ENTRYPOINT_LOCAL_RESOLVERS`), so Nginx boots even when the backend is down (API calls 502 until it's up) and follows the backend if its container IP changes. A plain `proxy_pass http://app:8080` makes Nginx exit at startup if `app` doesn't resolve
- **SPA fallback** — `try_files $uri $uri/ /index.html` so `/notes` survives a refresh
- **Caching** — `/assets/*` (content-hashed by Vite) is `immutable` for a year; `index.html` is `no-cache` so a new deploy is picked up on the next load. Plus gzip, `server_tokens off`, and `nosniff` / `X-Frame-Options: DENY` / `Referrer-Policy` headers

A `/healthz` endpoint backs the image's `HEALTHCHECK`.

#### Why these choices

- **Nginx, not `vite preview` or Spring Boot's `static/`.** `vite preview` is a dev tool, not built for real traffic. Serving the bundle from the Spring Boot JAR would tie frontend releases to backend releases. Nginx is a C program built for exactly this (static files + proxying), and the final image is ~50 MB
- **Multi-stage build.** The Node toolchain (~hundreds of MB, plus `node_modules`) is needed only to *produce* `dist/`. Shipping only `dist/` makes the image small, and leaves no source or build tools to attack
- **Backend address as runtime config.** `VITE_API_BASE_URL` is compiled into the JS, so per-environment values there would mean one image per environment. Leaving it empty (relative `/api/...` URLs) and moving the address into Nginx's `BACKEND_URL` gives **one image for every environment** — the "build once, deploy many" rule
- **Unprivileged Nginx base image.** Runs as a non-root user on port 8080, matching the backend image's non-root `spring` user. A compromised process inside the container doesn't have root
- **Health check covers only this container.** `/healthz` is answered by Nginx itself and never touches the backend. A backend outage shows as `/api` 502s, not as the frontend being "unhealthy". Start ordering is the compose file's job (`depends_on`), not the health check's

#### How it runs

- **Dev:** optional. `npm run dev` is the normal loop; `docker run -p 3000:8080 -e BACKEND_URL=http://host.docker.internal:8080 inote-frontend` runs the production image against the backend on the host
- **Production:** the `web` service in the backend repo's `docker-compose.prod.yml`, as a pre-built image (no `build:`, no source on the server). It shares a compose network with `app`, so the default `BACKEND_URL=http://app:8080` needs no override. It waits for `app` to be healthy (`depends_on: condition: service_healthy`) and publishes port 80. TLS is expected to be terminated in front of it

## CI/CD (GitHub Actions)

### Pipeline

```
Pull request   ──► build            (npm ci → lint → build)
Merge to main  ──► build ──► deploy (GitHub environment: production)
                               ├─ assume an AWS role through OIDC (no stored keys)
                               ├─ aws s3 sync dist/ → bucket (everything except index.html)
                               ├─ upload index.html last, with Cache-Control: no-cache
                               └─ invalidate /index.html in CloudFront and wait for it
```

Defined in `.github/workflows/ci-cd.yml`. A pull request only lints and builds and never touches AWS; the `deploy` job runs only for a push to `main` and only if `build` passed. The built `dist/` is uploaded as a workflow artifact by `build` and downloaded by `deploy`, so **what is deployed is exactly what was built and checked**, not a second build.

### Why OIDC instead of AWS access keys

GitHub issues each deploy job a short-lived signed token naming the repo and environment. AWS trusts GitHub as an identity provider and swaps the token for temporary credentials of a role, so no long-lived key is stored in GitHub. The role's trust policy accepts only `repo:<owner>/note-frontend:environment:production`, so another repo, or a job outside the `production` environment, cannot assume it. The role ARN, bucket name and distribution ID are repository **variables**, not secrets: none of them grants access on its own.

### Least-privilege deploy role

The frontend role is separate from the backend one. It can list the bucket, put and delete objects only under the `dist/` prefix, and create and read invalidations for the one CloudFront distribution. It has no access to ECS, ECR, RDS or IAM, so a compromised frontend pipeline cannot touch the backend.

### Upload order and cache headers

- Vite fingerprints every file in `assets/`, so those files never change under the same name. Uploading them first means a visitor never gets an `index.html` that points at files that are not there yet.
- `index.html` is the only file that names the current assets, so it is uploaded last with `Cache-Control: no-cache`, and then invalidated in CloudFront.
- `sync --delete` removes old files from the bucket, but only inside `dist/`, which is also all the role is allowed to delete.
- **Why invalidate only `/index.html`:** everything else has a new name on every build. This keeps the invalidation to one path, instead of `/*`.

### Why the build uses a committed `.env.production`

`VITE_*` values are compiled into the public bundle, so nothing secret can be in them. The committed `.env.production` holds only a relative `/api` base URL. CloudFront routes `/api/*` to the ALB, so the same bundle works without a hard-coded backend address (see [Configuration & Environment](#configuration--environment)).

### One deploy at a time

The deploy job uses a `concurrency` group with `cancel-in-progress: false`: a second deploy waits for the first and a running upload is never cancelled halfway, which would leave the bucket half old, half new. Pull request runs are cancelled when a newer commit arrives.

### What the pipeline does not do

- It does not create or change infrastructure (S3, CloudFront, the SPA rewrite function, IAM). That is done in the AWS console.
- No automated tests run yet; the gates are `eslint` and the type-checked build (`tsc -b` fails the build on type errors).
- No rollback step. To roll back, re-run the workflow on an older commit, or revert on `main`. The S3 bucket has versioning on, so overwritten files can also be restored by hand.

---

## Known Gaps & Trade-offs

Honest limitations, in case they come up:

| Gap | Impact | Notes |
|-----|--------|-------|
| **No mid-session 401 refresh** | After the 15-min access token expires, API calls fail until the user reloads (which triggers the bootstrap refresh) | Fix: make `request()` retry once on 401 after a single-flight `/refresh`, then log out on failure. Explicit token-passing was chosen first for simplicity; this is the natural next step |
| **Last-write-wins autosave** | Two people editing the same note can overwrite each other; no conflict detection or live collaboration | Would need versioning/ETag or CRDT/OT |
| **`ALL` filter ordering** | Cross-source order is only as correct as the pages loaded so far | Consequence of merging two independently paginated lists client-side |
| **Partial failure on Save** | If permissions save but unshare fails (or vice versa), state is left as-is for retry, not rolled back | Two endpoints, two transactions |
| **No long-press gesture** | Share/Delete opens from right-click or the visible "⋯" button; there is no long-press handler | The "⋯" button covers touch screens (iOS Safari doesn't fire `contextmenu` on long-press) |
| **No automated tests** | Behaviour verified manually | Hooks are the natural first unit-test target |
| **Unverified JWT decode** | Username shown could be wrong if a token were forged | Display-only by design; server is authoritative |
| **No Content-Security-Policy header** | Nginx sets `nosniff`/`X-Frame-Options`/`Referrer-Policy`, but no CSP, the strongest browser-side XSS mitigation | Needs testing against Tiptap/ProseMirror's inline styles before turning on |
| **TLS lives outside the container** | Nginx listens on plain HTTP. In prod the refresh cookie is `Secure`, so the app only works behind an HTTPS proxy/load balancer | Standard split (TLS at the edge), but it's a required piece of infra, not optional |
| **Backend sees `http` behind a TLS proxy** | Spring doesn't read `X-Forwarded-Proto` (no `server.forward-headers-strategy`), so an `https://` Origin never matches and prod calls still go through the CORS check | Works today because prod sets `CORS_ALLOWED_ORIGINS` to the site's origin. Enabling forward headers on the backend would make them truly same-origin |
| **No image registry for the Docker path** | The production site is the S3 + CloudFront build, deployed by GitHub Actions. The Nginx Docker image is still built by hand and `docker-compose.prod.yml` falls back to local tags | Only matters if the container path is used again: the workflow would also need to build and push that image |
