---
name: Leaf markdown workspace
overview: "Build Leaf, a single-user self-hosted Notion-like markdown workspace with an Angular 22 frontend and a Spring Boot 4.1 (Gradle, Java 21) API, using one GitHub repo as the database. Identity-only GitHub OAuth login with an owner allowlist, a self-issued JWT in an httpOnly cookie as the session, and a fine-grained PAT from config for repo access. Anyone else who wants Leaf clones it and runs their own instance. Tested with JUnit and MockRestServiceServer on the backend, Angular unit tests, and Playwright end-to-end against the packaged artifact with a stubbed OAuth provider and stubbed GitHub. Continuously deployed: a push to main that passes the suite builds one SHA-tagged image, deploys it, verifies readiness, and rolls back on its own if the check fails. Twelve phases, each with tickable steps and a done-when gate."
todos:
  - id: phase-0-setup
    content: ""
    status: pending
  - id: phase-1-poc-backend
    content: ""
    status: pending
  - id: phase-1-poc-frontend
    content: ""
    status: pending
  - id: phase-1-poc-close
    content: ""
    status: pending
  - id: phase-2-backend-foundation
    content: ""
    status: pending
  - id: phase-3-single-user
    content: ""
    status: pending
  - id: phase-4-pages-api
    content: ""
    status: pending
  - id: phase-5-frontend-foundation
    content: ""
    status: pending
  - id: phase-6-notion-ui
    content: ""
    status: pending
  - id: phase-7-editor
    content: ""
    status: pending
  - id: phase-8-hardening
    content: ""
    status: pending
  - id: phase-9-ship
    content: ""
    status: pending
  - id: phase-10-cd
    content: ""
    status: pending
  - id: phase-11-github-app
    content: ""
    status: pending
isProject: false
---

# Leaf: single-user Notion-like markdown workspace on GitHub

## Product

Personal notes app named **leaf**, built for **one user: you**. The UI looks like Notion (sidebar, nested pages, search palette, clean page chrome). Every page is a markdown file in one GitHub repo, so the app's communication with storage is markdown files over the GitHub API. There is no SQL or NoSQL database anywhere.

Distribution model: anyone else who wants Leaf clones the repo, registers their own OAuth App, creates their own token, and runs their own instance. That means there is no tenancy, no sharing, and no per-user state — but it also means **the self-hosting setup guide is a first-class deliverable**, not an afterthought.

## Stack

- Frontend: Angular 22 (standalone components, signals) plus Tailwind CSS, markdown-first editor
- Backend: Spring Boot 4.1 on Java 21, Gradle Kotlin DSL, Spring Security 7
- Security: identity-only GitHub OAuth login, owner allowlist of exactly one, self-issued JWT in an httpOnly cookie as the session, resource server validation on every request
- Storage: one GitHub repo from config, reached with a fine-grained PAT
- Testing: JUnit with `MockRestServiceServer` on the backend, Angular unit tests, and Playwright for end-to-end UI tests

Spring Boot 4 renamed the security starters, so the dependency list is:

- `spring-boot-starter-webmvc` (replaces `spring-boot-starter-web`)
- `spring-boot-starter-security`
- `spring-boot-starter-security-oauth2-client` (replaces `spring-boot-starter-oauth2-client`)
- `spring-boot-starter-security-oauth2-resource-server` (replaces `spring-boot-starter-oauth2-resource-server`)
- `spring-boot-starter-validation`, `spring-boot-starter-actuator`, `spring-boot-configuration-processor`

Angular 22 requires TypeScript 6 and **Node 22 or newer**, the prerequisite most likely to block a fresh machine.

## Security architecture

Two credentials with two completely separate jobs, which is what makes the single-user design simple without being sloppy.

```mermaid
sequenceDiagram
  participant User
  participant Web as Angular
  participant Api as SpringBoot
  participant GH as GitHub

  User->>Web: Open app
  Web->>Api: GET /api/auth/me with JWT cookie
  alt No valid JWT
    Web->>Api: Full page navigation to /oauth2/authorization/github
    Api-->>User: Redirect to GitHub authorize, scope read:user, with PKCE
    User->>Api: Callback with code
    Api->>GH: Spring exchanges code and loads the profile
    Api->>Api: Reject unless login equals LEAF_OWNER_LOGIN
    Api->>Api: Mint JWT, discard the OAuth token
    Api-->>Web: Set-Cookie and redirect to frontend
  end
  Web->>Api: GET /api/pages then PUT page
  Api->>GH: Trees and Contents API with the PAT from config
```



### Login proves identity and nothing else

The OAuth App requests only `read:user`. It never touches repository data, so the old objection to OAuth Apps, that the `repo` scope grants access to everything you can reach, does not apply here. Spring's `oauth2Login()` handles the handshake with **PKCE** enabled via `OAuth2AuthorizationRequestCustomizers.withPkce()` and loads the profile from the user-info endpoint, so the app never handles a GitHub token during login at all. A no-op `OAuth2AuthorizedClientRepository` ensures nothing is persisted.

### The owner allowlist is the critical control

Because the app holds its own repo credential, **anyone who completes the OAuth flow would otherwise get access to your notes.** The login success handler therefore compares the authenticated login against `LEAF_OWNER_LOGIN` and refuses to mint a JWT for anyone else, redirecting to a plain "not authorized" screen. This single check is what makes a publicly reachable single-user instance safe, and it gets an explicit test in Phase 8.

Authorization elsewhere collapses accordingly: there is one authority, `ROLE_OWNER`, and no `canWrite` question, because a user who is not the owner never gets a session at all.

### Repo access uses a fine-grained PAT from config

`GITHUB_TOKEN` holds a fine-grained personal access token scoped to **Contents: read and write on the single notes repo**, and `LEAF_REPO` names `owner/repo`. Both are environment config, so the process holds nothing durable and any instance can serve any request.

This is deliberately simpler than deriving installation tokens from a GitHub App, and for a single-user self-hosted instance the simplification is worth it: no App registration, no private key, no App JWT signing, no installation token exchange or cache, and no commit-attribution plumbing, because a PAT already commits as you. The cost is credential hygiene: a PAT is long-lived and rotated by hand. Phase 11 exists to migrate to a GitHub App when that trade stops feeling right.

Note which secret matters. A leaked OAuth client secret buys an attacker nothing but the ability to ask GitHub who someone is. **The PAT is the crown jewel**, and Phase 8 treats it that way.

### The JWT

The cookie carries a self-issued JWT with `sub`, `login`, and `avatar`. It is the session, not a GitHub credential.

- Minting: a custom `AuthenticationSuccessHandler` uses `NimbusJwtEncoder`, sets the `leaf_token` cookie, and redirects to the frontend.
- Validation: `oauth2ResourceServer(jwt)` with a custom `BearerTokenResolver` reading the cookie instead of the `Authorization` header, and a `JwtAuthenticationConverter` granting `ROLE_OWNER`.
- Cookie: httpOnly, `Path=/`, `Secure` in production, `SameSite=Lax` in development and `Strict` once single-origin.
- Lifetime: 12 hours, with a filter re-issuing the cookie when under 2 hours remain.
- Signing: RSA from `LEAF_JWT_PRIVATE_KEY` in every environment, so the same code path runs everywhere and restarts do not invalidate sessions.

**CSRF stays enabled.** A credential in a cookie is attached automatically by the browser, which is exactly the cross-site risk an `Authorization` header avoids, so `CookieCsrfTokenRepository.withHttpOnlyFalse()` pairs with Angular's built-in XSRF support, with `SameSite` as defense in depth.

**Statelessness wrinkle:** the API runs `SessionCreationPolicy.STATELESS`, but the OAuth handshake must remember the authorization request between redirect and callback, so it uses a cookie-based `AuthorizationRequestRepository`. That cookie must be `SameSite=Lax`, not `Strict`, or it will be withheld on the top-level navigation back from github.com.

**Known limitation:** a JWT cannot be revoked server-side without state, so logout clears the cookie and a stolen token stays valid until it expires. With a single user, the practical response to a suspected theft is rotating `LEAF_JWT_PRIVATE_KEY`, which invalidates every outstanding token at once.

### GitHub rate limits shape the design

Secondary limits allow roughly **80 content-generating requests per minute and 500 per hour**, and GitHub advises serial rather than concurrent writes with at least one second between them. Every save in Leaf is a commit, so a 500-per-hour ceiling means about eight saves a minute sustained. Phase 7 therefore treats a commit as a checkpoint, not a keystroke: a 3 to 5 second idle debounce, coalesced pending edits, a serial write queue enforcing the one-second spacing, and an explicit save shortcut. Reads use conditional requests with `ETag` in Phase 8, where a `304 Not Modified` does not count against the primary budget. Being single-user means the primary hourly budget is never in danger.

## Twelve-factor audit

Checked factor by factor against [the twelve-factor app](https://12factor.net), with the mechanism that satisfies each one named so it can be verified rather than assumed.

**I. Codebase.** One git repo, many deploys, which is literally the distribution model here. Backend and frontend are one app rather than two, because they build into a single artifact and deploy together.

**II. Dependencies.** Gradle and npm declare everything, lockfiles are committed, and CI installs with `npm ci`. Two implicit dependencies needed pinning and now do: the Gradle Java toolchain declares JDK 21 so the build provisions it rather than trusting the machine, and `.nvmrc` plus an `engines` field pins Node. The OCI image pins the JRE for the run stage.

**III. Config.** Every credential and every deploy-varying value comes from the environment in development as well as production: `GITHUB_TOKEN`, `LEAF_REPO`, `LEAF_OWNER_LOGIN`, `LEAF_JWT_PRIVATE_KEY`, the OAuth client id and secret, `GITHUB_API_BASE_URL`, `PORT`, and the frontend URL. The repo passes the litmus test of being publishable at any moment without leaking anything. The frontend needs no runtime config at all, because single-origin deployment lets it call relative `/api` paths. Spring profiles carry developer conveniences only, never credentials, which is the one mild liberty taken with the factor's dislike of named environments.

**IV. Backing services.** GitHub is the single backing service, addressed through `GITHUB_API_BASE_URL` and `LEAF_REPO`, so swapping in a mock for tests or a different repo for a second instance is a config change.

**V. Build, release, run.** The Gradle build produces one immutable artifact with the Angular bundle inside; config is injected at run time and never baked in. Phase 10's pipeline enforces the separation rather than trusting it: the image is built once in CI, tagged with the commit SHA, and that exact image is what deploys, so no release can differ from what the tests ran against. Because every prior SHA tag stays in the registry, a rollback is a redeploy rather than a rebuild, and the pipeline performs one automatically when a readiness check fails.

**VI. Processes.** No server-side session, no token store, no sticky anything: the JWT cookie carries identity and the credentials come from config, so any instance can serve any request. Two in-memory structures remain and both are legitimate. The ETag cache is rebuildable from GitHub. The serial write queue is a transient batching buffer, and the honest reason it is safe is that **the browser remains the source of truth for unsaved text** — a hard kill loses at most a few seconds of queued commits, and the client still holds the buffer and retries.

**VII. Port binding.** Embedded Tomcat binds `PORT`, with no external web server required.

**VIII. Concurrency.** The app is share-nothing except that write queue, so a second replica would need a shared queue to keep honouring GitHub's write pacing. For one user that is not a limitation but the correct topology, and it makes the single-writer assumption behind `sha` concurrency literally true.

**IX. Disposability.** Graceful shutdown is on by default in Spring Boot 4, so the work is the shutdown timeout plus draining the write queue. Startup is deliberately kept fast and network-free: reachability of GitHub is a **readiness health indicator**, not a boot-time check, so a GitHub outage leaves the process starting normally and reporting not-ready instead of refusing to start. Config validation stays at startup because it is local and instant.

**X. Dev/prod parity.** The same backing service in both, differing only by repo, which avoids the classic trap of one datastore in development and another in production. Every key comes from the environment in both, so there is no dev-only code path. The known gap is the Angular dev server plus proxy versus the single-origin jar, mitigated by spike 7 exercising the production topology in week one and by CI booting the packaged artifact on every build.

**XI. Logs.** Structured JSON to stdout via `logging.structured.format.console`, no file appenders, request id in the MDC, and no log routing owned by the app.

**XII. Admin processes.** Key generation and repo seeding are entry points **inside the shipped jar**, invokable in the deployed environment against the same release, rather than Gradle tasks that only exist on a developer machine.

Verdict: all twelve are satisfied, with two constraints stated rather than hidden — the write queue means scaling out needs a shared queue, and a JWT cannot be revoked without state, for which rotating the signing key is the answer.

Other standards folded in: RFC 9457 Problem Details for errors, Actuator health with liveness and readiness probes, HSTS alongside the CSP, WCAG 2.2 AA as the accessibility target, conventional commits, and an SBOM from the build.

## Testing strategy

Four layers, each testing what it is actually good at.

**Backend unit and slice tests.** `@WebMvcTest` for controllers with a mock JWT, and `MockRestServiceServer` around `GitHubClient` so no test ever calls GitHub. This is where path traversal, allowlist logic, and `sha` conflict mapping get pinned down.

**Angular unit tests.** Services, the auth guard, interceptors, and the tree builder, which is pure logic and cheap to test directly.

**Playwright end-to-end.** The layer that catches what unit tests structurally cannot: the OAuth redirect chain, the cookie actually being set with the right flags, CSRF working without hand-written headers, autosave debouncing in a real browser, and keyboard-only navigation. Specs live in `e2e/` at the repo root, because they span both halves of the app.

Two problems have to be solved for Playwright to be useful here rather than flaky, and the plan's existing config discipline solves both:

- **Getting past GitHub login.** Scripting GitHub's real sign-in page is a dead end: CAPTCHAs, 2FA, and rate limits make it unreliable and it is not what we are trying to test. Instead, because every OAuth provider URI is configuration, a test profile points the authorization and token URIs at a local stub. One spec drives the full redirect chain against that stub to prove the flow works. Every other spec skips it entirely: a fixture mints a valid JWT with the test signing key and injects it with `context.addCookies()`, saved as `storageState` so the suite starts authenticated and fast.
- **Not hammering GitHub.** `GITHUB_API_BASE_URL` points at a stubbed GitHub for the whole suite, which makes tests deterministic, immune to the 500-content-writes-per-hour ceiling, and able to return a 409 or a `Retry-After` on demand so the conflict and rate-limit paths are actually testable. Note this stub must be at the backend boundary, not Playwright's browser-level route mocking, because the GitHub calls originate server-side.

A second, smaller tier guards against the mocks drifting from reality: a handful of specs run nightly or pre-release against **real GitHub and a scratch repo**, covering create, edit, and delete. That keeps the fast suite fast while still catching contract changes.

Playwright runs against the **packaged single-origin artifact**, the same one CI already boots, so the thing under test is the thing that ships rather than the dev-server topology.

## How to use this plan

Twelve phases, the last one optional. Every step is a checkbox you tick as you finish it, and every phase ends with a **Done when** gate; do not start the next phase until that gate is true. Phases 2 to 9 are the development work, ordered so the app is runnable at the end of each one, and Phase 10 is the point after which you stop deploying by hand.

```mermaid
flowchart TD
  P0[Phase 0 Setup] --> P1[Phase 1 POC spikes]
  P1 --> P2[Phase 2 Backend foundation]
  P2 --> P3[Phase 3 Single user access]
  P3 --> P4[Phase 4 Pages API]
  P4 --> P5[Phase 5 Frontend foundation]
  P5 --> P6[Phase 6 Notion UI]
  P6 --> P7[Phase 7 Editor and sync]
  P7 --> P8[Phase 8 Hardening]
  P8 --> P9[Phase 9 Ship first deploy by hand]
  P9 --> P10[Phase 10 Continuous deployment]
  P10 --> P11[Phase 11 Optional GitHub App]
```



Target layout:

```
leaf/
  backend/    Spring Boot 4.1, Gradle Kotlin DSL, Java 21
  frontend/   Angular 22 app
  e2e/        Playwright specs, fixtures, and stubs
  poc/        scratch requests and NOTES.md
  .github/    CI and deploy workflows, Dependabot, CodeQL
  .env.example
  README.md
  .gitignore
```

---

## Phase 0: Machine setup and repo bootstrap

Goal: a verified toolchain and an empty git repo to build in. About 20 minutes.

- [x] Confirm JDK 21 with `java -version` and `JAVA_HOME` set
- [x] Confirm Node 22 or newer with `node -v`, plus `npm -v`
- [x] Confirm `git --version`
- [x] Confirm that you can register OAuth Apps on your account
- [x] Confirm ports 8080 and 4200 are free
- [x] Choose the project folder (I will look for an existing `Projects`, `Developer`, or `repos` directory and ask if ambiguous), create `leaf/`, `git init`, and `move_agent_to_root` into it
- [x] Commit a `.gitignore` covering `build/`, `.gradle/`, `node_modules/`, `dist/`, `application-local.yml`, `.env`, `*.pem`, `test-results/`, `playwright-report/`, and `e2e/.auth/`
- [ ] Agree the commit convention (conventional commits) and commit lockfiles from the start

Gradle is not needed; the generated backend ships `gradlew`.

**Done when:** all versions print and meet the minimums, and the empty repo has its first commit.

---

## Phase 1: POC spikes

Goal: settle every risky integration before feature work starts. Seven spikes, roughly six hours total, ordered so each can only fail for its own reason. Spikes 1 and 7 are scratch work under `poc/`; spikes 2 to 6 are built directly in `backend/` and `frontend/` as the first thin vertical slices, each as its own commit.

### Spike 1: GitHub really can be the database (45 min, no application code)

The architecture collapses if GitHub's write semantics do not support editing, so prove it with curl or Postman before any Java exists. Create the **fine-grained PAT the app will actually use**, scoped to Contents read and write on one repo. Keep the requests in `poc/github-api/`.

- [ ] Create the notes repo with `auto_init: true`
- [ ] Create the fine-grained PAT, Contents read and write, that single repo only, with an expiry you note down
- [ ] Create `Welcome.md` through the Contents API with base64 content
- [ ] Read it back and capture the blob `sha`
- [ ] Update it with the correct `sha`, then again with a stale `sha`
- [ ] Confirm the commits are attributed to you rather than to a bot
- [ ] Fetch `git/trees/{branch}?recursive=1` and note the `truncated` flag
- [ ] Delete the file, then record the `x-ratelimit-*` headers
- [ ] Fire ten rapid writes in a row and watch for secondary rate limiting
- [ ] Confirm the token is refused against a different repo

**Done when:** the repo's history shows create, update, and delete from API calls alone, attributed to you; the stale-`sha` attempt returned a conflict instead of silently overwriting; the token demonstrably cannot touch anything else; and you have measured how the API behaves when writes come too fast.

This also settles a gotcha worth learning early: a repo created **without** `auto_init` has no commits and therefore no default branch, so the Trees API returns 404 until the first file is written.

### Spike 2: identity-only login with an owner allowlist (75 min)

- [ ] Generate the project at start.spring.io: Gradle Kotlin DSL, Java 21, Spring Boot 4.1, with webmvc, security, OAuth2 client, OAuth2 resource server, validation, actuator, configuration processor
- [ ] Register an OAuth App with scope `read:user` only and callback `http://localhost:8080/login/oauth2/code/github`
- [ ] Enable `oauth2Login()` with PKCE and confirm the raw handshake works before touching JWTs
- [ ] Register a no-op `OAuth2AuthorizedClientRepository` so the OAuth token is never persisted
- [ ] Add `JwtService` using `NimbusJwtEncoder` with the key from `LEAF_JWT_PRIVATE_KEY`
- [ ] Success handler: reject unless the login equals `LEAF_OWNER_LOGIN`, otherwise mint the JWT and set the `leaf_token` cookie httpOnly
- [ ] Sign in with a second GitHub account, or temporarily change the allowlist value, and confirm the rejection path
- [ ] Decode the cookie once by hand to confirm it carries claims only and no GitHub credential

**Done when:** signing in as yourself lands you back with an httpOnly `leaf_token` cookie carrying your login, **and signing in as anyone else is refused with no session created**.

### Spike 3: resource server over the cookie, plus PAT-backed GitHub calls (60 min)

- [ ] Configure `oauth2ResourceServer(jwt)` with a `NimbusJwtDecoder` over the same signing key
- [ ] Custom `BearerTokenResolver` reading `leaf_token` from cookies instead of the `Authorization` header
- [ ] `JwtAuthenticationConverter` granting `ROLE_OWNER`
- [ ] `SecurityFilterChain`: OAuth2 login endpoints public, all `/api/**` authenticated, `SessionCreationPolicy.STATELESS`
- [ ] Cookie-based `AuthorizationRequestRepository` with `SameSite=Lax` so the handshake works without a session
- [ ] `GitHubClient` using `RestClient` with the PAT from config and `LEAF_REPO` as the target
- [ ] Read `Welcome.md` through the API to prove the whole chain

**Done when:** `GET /api/ping` returns 401 without the cookie and 200 with it; a tampered cookie gives 401; a real GitHub read succeeds using config alone; restarting the backend requires no re-login; and no `JSESSIONID` is ever issued.

### Spike 4: Angular to Spring wiring, cookies and CSRF (60 min)

- [ ] `ng new` the frontend
- [ ] Add `proxy.conf.json` mapping `/api`, `/oauth2`, and `/login/oauth2` to port 8080, so the cookie is first-party and dev needs no CORS
- [ ] Build one screen calling `GET /api/auth/me` and one button firing a protected POST
- [ ] Keep CSRF enabled with `CookieCsrfTokenRepository.withHttpOnlyFalse()` and add the `CsrfCookieFilter` if the cookie is not emitted
- [ ] Make the login button a full-page navigation to `/oauth2/authorization/github`
- [ ] Switch the OAuth App callback to `http://localhost:4200/login/oauth2/code/github`
- [ ] Confirm no Angular code ever reads or sets the JWT

**Done when:** the POST succeeds from Angular without you writing any CSRF header code, the JWT is invisible to JavaScript, and a 401 lands the user on the login route.

Two lessons this spike exists to surface: Spring Security 6 and 7 usually need a small `CsrfCookieFilter` before the CSRF cookie reaches an SPA, and the OAuth login cannot be an XHR call, because a browser will not follow a cross-origin OAuth redirect chain inside fetch.

### Spike 5: CodeMirror 6 inside Angular 22 (45 min)

CodeMirror is not Angular-aware and Angular 22 defaults components to `OnPush`, so this needs deliberate handling rather than luck.

- [ ] Standalone editor component wrapping CodeMirror 6 with `@codemirror/lang-markdown`
- [ ] Expose the document value through signals
- [ ] Render a preview with `marked` and sanitize with DOMPurify
- [ ] Add debounced autosave at 3 seconds idle to a stub endpoint
- [ ] Destroy the CodeMirror view on component teardown

**Done when:** typing updates the preview, the network tab shows one save per idle pause rather than one per keystroke, and navigating away and back leaves no duplicated editors or detached listeners.

### Spike 6: the Notion look (45 min)

- [ ] Install Tailwind into the Angular 22 build
- [ ] Static shell with mock data: roughly 240px sidebar, nested page tree, page canvas with generous padding
- [ ] Ctrl or Cmd+K palette overlay
- [ ] Light and dark neutral palettes
- [ ] Verify with a production `ng build`, not just `ng serve`

**Done when:** it reads as Notion-like at a glance and the production build still has the styles, which matters because Angular 22 moved to a Vite-based pipeline and deprecated Webpack support.

### Spike 7: deploy dry run before there is anything to lose (60 min)

- [ ] Package the Angular production build as static resources served by the Spring Boot jar (single origin)
- [ ] Put it behind a real https origin with a tunnel or free host
- [ ] Register that callback on a second OAuth App
- [ ] Supply every secret as an environment variable
- [ ] Sign in, reload, then restart the backend and reload again
- [ ] From a different browser or account, confirm the allowlist refuses access on the public URL

Single-origin sidesteps the cross-site cookie problems (`SameSite`, `Secure`, third-party cookie blocking) that otherwise surface only at the very end.

**Done when:** the flow works on a non-localhost https origin, the cookie shows `Secure` and httpOnly, a restart is invisible to you, and a stranger hitting the public URL cannot get in.

### Go/no-go review

- [ ] Write `poc/NOTES.md` with what each spike proved
- [ ] Decide the autosave cadence from what spike 1 showed about write limits
- [ ] Decide how edit conflicts surface to the user
- [ ] Note the PAT expiry date and where the rotation reminder lives
- [ ] Turn anything that failed into a scoped follow-up

**Done when:** those decisions are written down and no spike is left in an unknown state.

---

## Phase 2: Backend foundation

Goal: turn the spike code into a real application skeleton. Package root `dev.leaf.api`.

- [ ] Reorganize into feature packages: `config/`, `security/`, `github/`, `pages/`
- [ ] `LeafProperties` and `GitHubProperties` with `@ConfigurationProperties` and validation annotations
- [ ] Cookie writer centralizing name, `Path`, httpOnly, `Secure`, and `SameSite` per environment
- [ ] `JwtService` with mint and parse operations
- [ ] Sliding re-issue filter refreshing the cookie when under 2 hours remain
- [ ] Security response headers including a Content Security Policy using Angular's `ngCspNonce` for inline styles, plus HSTS
- [ ] `GET /api/auth/me` built from claims, `POST /api/auth/logout` clearing the cookie
- [ ] `@RestControllerAdvice` mapping GitHub, JWT, and validation failures to RFC 9457 Problem Details
- [ ] Twelve-factor config pass: every secret and `LEAF_REPO`, `GITHUB_API_BASE_URL`, and `PORT` from the environment in development as well as production
- [ ] Structured JSON logging to stdout via `logging.structured.format.console`, no file appenders, request id in the MDC
- [ ] Actuator health with `management.health.probes.enabled` for liveness and readiness
- [ ] Graceful shutdown timeout via `spring.lifecycle.timeout-per-shutdown-phase`
- [ ] Pin runtimes explicitly: Gradle Java toolchain for JDK 21, plus `.nvmrc` and an `engines` field for Node
- [ ] GitHub Actions CI workflow building and testing both sides, using `npm ci`
- [ ] CI also packages the single-origin artifact and boots it as a smoke check, so dev/prod parity is verified on every build and the same job later hosts the Playwright run
- [ ] Verify no token ever appears in logs

**Done when:** `./gradlew bootRun` starts clean with config only from the environment, login and logout work end to end, `/api/auth/me` reflects the claims, a long-lived tab silently gets a refreshed cookie, logs are JSON on stdout, health probes respond, CI is green, and the CSP is active without breaking the app.

---

## Phase 3: Single-user access control and workspace bootstrap

Goal: make the single-user assumption explicit and fail loudly when the instance is misconfigured. This is a small phase, and that is the point: the multi-tenant work it replaces no longer exists.

- [ ] Fail fast at startup with actionable messages when `GITHUB_TOKEN`, `LEAF_REPO`, `LEAF_OWNER_LOGIN`, or `LEAF_JWT_PRIVATE_KEY` is missing or malformed, using local validation only so startup stays fast and network-free
- [ ] Expose PAT-can-reach-the-repo as a **readiness health indicator** rather than a boot-time check, so a GitHub outage reports not-ready instead of preventing startup
- [ ] Owner allowlist enforced in the login success handler, with a dedicated not-authorized redirect
- [ ] Log every rejected login attempt with the attempted login name
- [ ] Resolve the branch from config, falling back to the repo default, cached after first successful lookup
- [ ] Seed `Welcome.md` lazily on first workspace load, or via the one-off seeding task, rather than during startup
- [ ] Read and write `.leaf/workspace.json` for UI preferences such as last opened page
- [ ] Tests: allowlist accepts the owner, rejects everyone else, and startup validation catches each missing variable

**Done when:** a misconfigured instance refuses to start with a message that tells you what to fix, an unreachable GitHub leaves the process running but not ready, a non-owner cannot obtain a session, and a brand new empty repo gets a Welcome page on first load.

---

## Phase 4: Pages API over GitHub

Goal: full CRUD on markdown pages, with GitHub as the only store. This is the heart of the app.

- [ ] `GitHubClient` methods for recursive trees and contents get, put, delete against `LEAF_REPO`
- [ ] `PageTreeBuilder` converting the flat tree into nested pages: keep `.md`, hide `.leaf/`, derive titles from filenames
- [ ] `GET /api/pages` returning the tree, surfacing the `truncated` flag as a warning
- [ ] `GET /api/pages/**` returning raw content, `sha`, and parsed frontmatter `title` and `icon`
- [ ] `PUT /api/pages/**` create and update, requiring `sha` for updates, mapping GitHub conflicts to 409
- [ ] `DELETE /api/pages/**` with `sha`
- [ ] `POST /api/pages/move` for rename and move (start with create-then-delete; note the Git Data API as the atomic single-commit upgrade)
- [ ] `PagePathValidator` rejecting `..`, absolute paths, and anything not ending in `.md`
- [ ] Tests: `@WebMvcTest` on `PageController` with a mock JWT, `MockRestServiceServer` on `GitHubClient`, and a path traversal attempt

**Done when:** every page operation is exercisable from curl with a real cookie against the real repo, the commit history reads sensibly, and a stale `sha` returns 409 rather than clobbering.

---

## Phase 5: Frontend foundation

Goal: the app authenticates and routes correctly, without the workspace UI yet. Simpler than a multi-tenant app: there is no repo picker, because the repo is a deployment decision.

- [ ] Routes: `/login`, `/not-authorized`, `/workspace/**`, with a wildcard fallback
- [ ] `AuthService` with signal-based state, bootstrapped from `GET /api/auth/me` on app init
- [ ] `authGuard` for signed-in
- [ ] Interceptors: `withCredentials`, 401 redirect to login, Problem Details surfaced as readable errors
- [ ] Login screen with a single full-page navigation to `/oauth2/authorization/github`
- [ ] Not-authorized screen explaining that this instance belongs to one person and pointing at the clone-and-self-host path
- [ ] App shell layout with header showing avatar, repo name, and logout

Playwright arrives here, as soon as there are real screens to drive, so specs accumulate alongside features instead of being retrofitted at the end.

- [ ] `npm init playwright@latest` in `e2e/`, with a `webServer` config that boots the packaged single-origin jar under a test profile
- [ ] Test-profile config pointing the OAuth authorization and token URIs at a local stub, and `GITHUB_API_BASE_URL` at a stubbed GitHub
- [ ] A fixture that mints a JWT with the test signing key, injects it via `context.addCookies()`, and saves `storageState` so most specs start signed in
- [ ] Spec: the full login redirect chain against the stubbed provider ends on the workspace with an httpOnly cookie set
- [ ] Spec: a non-owner login lands on the not-authorized screen and no session cookie is issued
- [ ] Spec: a deep link while signed out redirects to login
- [ ] Traces and screenshots retained on failure, with `trace: 'on-first-retry'`

**Done when:** a cold visit lands on login, signing in lands straight on the workspace, a non-owner sees the not-authorized screen, a deep link while signed out redirects to login, nothing in the frontend touches a token, and `npx playwright test` proves all of that without a human clicking anything.

---

## Phase 6: Notion-like workspace UI

Goal: it looks and navigates like Notion, driven by real data from Phase 4.

- [ ] Sidebar with workspace header, collapse toggle, and recursive `page-tree` component
- [ ] Expand and collapse state persisted per page
- [ ] Page actions: new page, new folder, rename, delete, with confirmation on delete
- [ ] Breadcrumbs plus an editable page title that syncs to frontmatter
- [ ] Ctrl or Cmd+K command palette with fuzzy filtering over the page tree
- [ ] Light and dark theme toggle persisted locally
- [ ] Loading skeletons and empty states for a brand new repo
- [ ] Playwright specs: create a page and see it appear in the sidebar, rename it, navigate by clicking, delete it with confirmation, and reach a nested page through the Ctrl or Cmd+K palette using the keyboard only
- [ ] Playwright spec: the empty-repo state renders when the stubbed tree comes back with no pages

**Done when:** you can create, rename, navigate, and delete pages entirely through the UI, the sidebar reflects the actual repo contents after a refresh, and the same journey passes headless in Playwright.

---

## Phase 7: Editor and sync

Goal: writing feels good, never silently loses work, and stays inside GitHub's write limits.

- [ ] Promote the spike 5 editor into `features/workspace`
- [ ] Preview toggle and split view
- [ ] Autosave at 3 to 5 seconds idle, coalescing pending edits into one commit
- [ ] Serial write queue on the backend enforcing at least one second between content-generating requests
- [ ] Honour `Retry-After` with exponential backoff on secondary rate limiting, and tell the user rather than failing silently
- [ ] Explicit Ctrl or Cmd+S to force an immediate save, with a saving, saved, or error indicator
- [ ] 409 conflict UX offering reload or overwrite, showing which version is newer
- [ ] Handle a 401 mid-edit by preserving the buffer and prompting re-login rather than discarding text
- [ ] Warn on navigation away with unsaved changes
- [ ] Drain the write queue on shutdown so an in-flight save either commits or fails cleanly

This is where the stubbed GitHub earns its keep, because failure modes that are awkward to provoke against the real API are one stub response away.

- [ ] Playwright spec: typing produces exactly one save request per idle pause, using `page.clock` to advance the debounce rather than waiting in real time
- [ ] Playwright spec: a stubbed 409 on save shows the conflict prompt, and both reload and overwrite resolve it
- [ ] Playwright spec: a stubbed 403 with `Retry-After` surfaces a rate-limit message instead of failing silently
- [ ] Playwright spec: clearing the cookie mid-edit prompts re-login with the typed text still in the editor afterwards
- [ ] Playwright spec: the unsaved-changes warning fires on navigation away

**Done when:** an hour of continuous writing stays well under 500 commits, editing the same page from GitHub's web UI mid-session produces a clear conflict prompt, an expired session mid-edit never costs you the paragraph you were writing, and each of those three failure paths has a spec that fails if the handling regresses.

---

## Phase 8: Hardening

Goal: the parts that decide whether this survives daily use.

- [ ] Backend tests: allowlist enforcement, cookie resolver, claim to authority mapping, path validation, page CRUD
- [ ] Frontend tests: services, guard, interceptors, tree builder logic
- [ ] Playwright suite runs in CI against the packaged artifact, in the job that already boots it, with traces uploaded as artifacts on failure
- [ ] Make the suite a required check, and quarantine rather than tolerate any flaky spec
- [ ] Add `@axe-core/playwright` and assert no serious or critical violations on login, workspace, and editor, which turns the WCAG target below into something enforced rather than aspirational
- [ ] Widen the browser matrix beyond Chromium to Firefox and WebKit, since the cookie and `SameSite` behaviour is exactly where engines differ
- [ ] Second test tier: a short create, edit, delete run against real GitHub and a scratch repo, scheduled nightly or pre-release, to catch the stub drifting from the real API
- [ ] Security review: cookie flags, `SameSite`, CSRF enforced on writes, CSP effective, no token in logs or error bodies, clock skew
- [ ] Treat the PAT as the crown jewel: confirm its scope is one repo, document rotation, and set a calendar reminder before its expiry
- [ ] Key rotation story for `LEAF_JWT_PRIVATE_KEY`, noting that rotating it signs everyone out, which is also the incident response for a stolen cookie
- [ ] Dependabot for Gradle and npm, plus CodeQL scanning in CI
- [ ] Cache the tree with ETag conditional requests, since a `304` does not count against the primary rate budget
- [ ] Handle rate-limit exhaustion with a clear message and reset time
- [ ] Accessibility pass against WCAG 2.2 AA: keyboard navigation, focus management in the palette, aria roles on the tree
- [ ] Verify behaviour against a repo large enough to trigger the truncated tree flag
- [ ] Generate an SBOM as part of the build

**Done when:** tests pass on both sides including the allowlist rejection case, the Playwright suite is green on every browser in the matrix and blocking on merge, axe reports no serious violations, CI runs dependency and code scanning, the rate-limit paths have been exercised deliberately, the palette and tree are fully keyboard operable, and you can explain in one paragraph what an attacker gets from a stolen cookie versus a leaked PAT.

---

## Phase 9: Ship the first deploy by hand

Goal: a running deployment, and a README good enough that a stranger can run their own Leaf. Do this one manually and deliberately, because automating a deploy you have never performed just means debugging two things at once. Phase 10 removes the manual part.

- [ ] Gradle task building the Angular production bundle into the backend's static resources (single origin)
- [ ] Production OAuth App with the real callback URL and `read:user` scope
- [ ] Produce a versioned, immutable release artifact and an OCI image via `bootBuildImage`, with no configuration baked in
- [ ] `.env.example` listing every variable with a comment explaining where to get it
- [ ] Deploy the jar or image to the chosen host, injecting all config as environment variables
- [ ] Tag the release and retain the previous image so a rollback is a deploy rather than a rebuild
- [ ] Ship key generation and repo seeding as entry points inside the jar, invokable in the deployed environment against the same release, not as developer-only Gradle tasks
- [ ] Verify `Secure` and `SameSite=Strict` on the JWT cookie over https
- [ ] Self-hosting README: register the OAuth App, create the fine-grained PAT, set `LEAF_OWNER_LOGIN`, generate the signing key, run it, and the security model in plain language
- [ ] Record the POC findings that shaped the design
- [ ] Smoke test: sign in, create a page, edit, reload, restart the backend, delete, sign out, and confirm a second account is refused
- [ ] Point the real-GitHub Playwright tier at the deployed URL once as a post-deploy check, then leave it on its schedule

**Done when:** you can sign in on the deployed URL, edit a note, see the commit land in your GitHub repo attributed to you, a restart passes unnoticed, someone else could follow the README to stand up their own instance, and you have written down the exact commands the manual deploy took, because Phase 10 is mostly a transcription of those.

---

## Phase 10: Continuous deployment

Goal: a push to `main` that passes the suite ends up running, with no further input from you. Small changes should cost one commit, not a commit plus a deploy ritual.

The pipeline is deliberately one path to one environment, because there is one user and one instance. No staging tier, no promotion flow, no approval gate.

```mermaid
flowchart LR
  Push[Push to main] --> Test[Build, unit tests, Playwright]
  Test -->|red| Stop[Stop, nothing deploys]
  Test -->|green| Image[Build image tagged with commit SHA]
  Image --> Registry[Push to GHCR]
  Registry --> Deploy[Deploy that exact image]
  Deploy --> Ready[Poll readiness probe]
  Ready -->|healthy| Done[Done]
  Ready -->|unhealthy| Back[Roll back to previous SHA tag]
```



- [ ] Split the workflows: the existing CI workflow runs on every push and pull request, a new deploy workflow runs only on `main` and only after CI passes
- [ ] Gate deployment on the full suite, Playwright included, so a red test can never reach production
- [ ] Build the image **once** in CI and tag it with the commit SHA, never relying on a floating `latest`, so what is running is always identifiable and the previous tag is always still there to go back to
- [ ] Push to GitHub Container Registry using the built-in `GITHUB_TOKEN` with `packages: write`, which avoids managing any registry credential
- [ ] Deploy that same image rather than rebuilding at the destination, keeping build-once-run-anywhere honest; this is the one host-specific step, see below
- [ ] `concurrency: { group: deploy, cancel-in-progress: false }` so two quick pushes queue instead of racing each other onto one instance
- [ ] Post-deploy verification: poll `/actuator/health/readiness` until healthy with a timeout, treating a timeout as a failed deploy
- [ ] Automatic rollback to the previous SHA tag when verification fails, since nobody is watching the pipeline at two in the morning
- [ ] `paths-ignore` for documentation-only changes so editing the README does not restart the app
- [ ] Use a GitHub Environment with the instance URL attached, which gives a deployment history and a one-click view of what is live
- [ ] Expose the running commit SHA on `/actuator/info` via the Gradle git-properties plugin, so "is my change actually live" is one request rather than guesswork
- [ ] Enable Dependabot auto-merge for patch and minor updates once checks are green, which is where most of the "small changes" volume actually comes from
- [ ] Confirm failure notifications reach you, since a silent failed deploy is worse than a manual one
- [ ] Document the manual rollback command in the README next to the automatic one, for the case where the app is healthy but wrong

### The one host-specific step

Everything above is portable except the moment the image starts running, so pick the host when you reach this phase rather than now. The question that decides it is whether the host can deploy **the image you already built**, because rebuilding at the destination throws away the build-once guarantee and means the tests validated something other than what shipped.

- **A platform that accepts an image**, such as Fly.io via `flyctl deploy --image`. One secret, health-gated releases and rollback are native, and the CI-built image is what runs. The least work for the most of what this phase wants.
- **Your own VPS over SSH.** The workflow connects, pulls the SHA tag, and restarts the container. Total control, and the rollback is just deploying the previous tag, but it puts a long-lived SSH key in GitHub secrets and needs the host reachable from Actions.
- **Your own VPS, pull-based**, with the host polling GHCR on a timer. Nothing inbound and no SSH key in CI, which is a genuinely better security posture, at the cost of deploys lagging by the poll interval and rollback staying manual.
- **A platform with git integration**, such as Railway or Render. Fewest moving parts by far, but most of them rebuild from source on push, so the SHA-tagged image and the automatic rollback lose their meaning unless you use their deploy-an-image mode.

- [ ] Choose the host and replace the deploy and rollback steps above with its concrete commands
- [ ] Whichever you pick, keep the readiness poll and the rollback path, since those are what make an unattended deploy safe rather than merely automatic

Three things about this app make CD unusually low-risk, and one thing makes it slightly awkward.

**No database means no migrations.** The usual hardest part of automated deployment, schema changes that must be ordered against code changes, does not exist here, because storage is markdown files in a repo. The one analogous concern is the shape of `.leaf/workspace.json`, so read it forgivingly and treat unknown fields as harmless rather than versioning it.

**No secrets in CI.** Every credential lives on the host as environment config, so the pipeline needs only a deploy credential. The PAT, the signing key, and the OAuth client secret never enter GitHub Actions at all, which keeps the crown jewel out of the blast radius of a compromised workflow.

**Restarts are already safe.** Sessions survive them, because the JWT is signed with a key from config rather than a per-process secret, which Phase 1 spike 7 proved on purpose.

**The awkward part is downtime.** One instance means a deploy is a short outage. Zero-downtime would need two instances, and two instances would break the single-writer assumption behind the serial write queue and `sha` concurrency, so the right answer is to accept a few seconds rather than to scale out. It is genuinely fine here: the browser holds unsaved text and retries, so a deploy mid-sentence costs nothing. Deploy on push anyway, and if that ever feels disruptive, restrict the schedule rather than adding a replica.

**Done when:** you can fix a typo, commit, push, and walk away, and the change is live minutes later with the deployment recorded and the running SHA visible; a deliberately broken commit is stopped by the tests without reaching the instance; a deliberately broken *deploy*, such as a missing environment variable on the host, rolls itself back to the previous image; and a Dependabot patch update merges and deploys without you opening the PR.

---

## Phase 11 (optional, later): migrate repo access to a GitHub App

Goal: swap the long-lived PAT for short-lived derived credentials once the app is in daily use. Everything else stays as is, since only `GitHubClient`'s credential source changes.

- [ ] Register a GitHub App with the Contents permission and generate a private key
- [ ] Install it on your account against the notes repo
- [ ] `GitHubAppTokenService`: sign a 10-minute RS256 App JWT (`iat` 60 seconds in the past), exchange it at `POST /app/installations/{id}/access_tokens` scoped by `repository_ids` and a `contents` permissions subset
- [ ] Cache the one-hour token in memory with a five-minute safety margin, which stays a rebuildable cache rather than state
- [ ] Send `author` and `committer` on writes so commits stay attributed to you rather than the bot
- [ ] Swap `GitHubClient`'s credential source behind the existing interface, keeping the PAT path available via config
- [ ] Delete the PAT once the App path is proven

**Done when:** writes still land attributed to you, the app holds no long-lived GitHub credential, and a restart still requires no re-login.

---

## GitHub as the database

One recursive Trees call builds the whole sidebar. The Contents API handles read, create, update, and delete with base64 content and blob `sha` for optimistic concurrency, surfaced as 409. Being single-user makes the single-writer assumption behind that model literally true, with the only realistic conflict source being your own edits through GitHub's web UI. Folders are nested pages and each page is a `.md` file. Titles come from the filename when listing the tree, avoiding one API call per page, and from YAML frontmatter when a page is opened. An optional `.leaf/workspace.json` stores UI preferences.

```
Welcome.md
Projects/
  Leaf.md
Journal/
  2026-08-16.md
.leaf/
  workspace.json
```

## Local run

Angular dev server on `http://localhost:4200`, Spring Boot on `http://localhost:8080`, with `/api`, `/oauth2`, and `/login/oauth2` proxied so the cookie stays first-party. The development OAuth App callback is `http://localhost:4200/login/oauth2/code/github` once the proxy exists; spike 2 uses the direct `http://localhost:8080/...` callback while there is no proxy yet.

## Out of scope

Multi-user tenancy, sharing, block editor, real-time collaboration, Notion-style databases, image uploads.