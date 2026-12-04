# Auth Service

| | |
| --- | --- |
| Status | `Draft` |
| Repos | my-insaeng/insaeng-auth-service (new), my-insaeng/insaeng-service-config, my-insaeng/insaeng-service-template, my-insaeng/insaeng-platform |
| Created | 2026-12-04 |
| Updated | 2026-12-04 |

## Problem statement

Nothing on ash1 can be exposed publicly, because there is no sign-in or access control: the template's `notes` routes trust a placeholder `x-user-id` header. The first auth epic (insaeng-auth) was deleted on 2026-12-04 because its PRs were too large and it predated the shared service template, which now exists. Auth is re-planned from scratch on that template. It has to serve browser apps on `*.apps.jaewonyang.com`, the Flutter mobile app, CLIs and scripts, and services calling each other. Every service should declare per-route permissions in one ergonomic, consistent way.

## Goals

- `https://auth.apps.jaewonyang.com` signs in any Google account. The owner becomes admin on first sign-in, and nobody gets app access without a grant, admins included.
- Every app verifies one token format: a 5-minute EdDSA JWT access token ([RFC 9068](https://www.rfc-editor.org/rfc/rfc9068)) whose `aud` is that app, checked against auth's JWKS.
- Browser requests through the shared Traefik gate, the mobile app (code + PKCE), a CLI (device code) and a service (client credentials with `private_key_jwt`) each obtain that token and reach a test app.
- An app registers by adding an `App` resource to its `apps/<service>/` folder in insaeng-platform. A calling service registers with a `Client` resource that holds only a public key.
- A route declares its permission as an OpenAPI `security` scope, and `@insaeng/auth` checks it with Cedar policies kept in the app's repo. Routes are denied by default.
- A ban, sign-out or revoked grant takes effect on the next request through the gate, and on a bearer token within 5 minutes.

## Non-goals

- Sign-in UI in the Flutter app, a CLI binary, or moving the agent harness onto auth. Each adopts auth in its own plan, and this plan proves the flows with scripts.
- Identity providers other than Google, passkeys and MFA.
- Personal API keys. Scripts use a CLI login's refresh token.
- Kubernetes workload identity for services (see Open questions).
- Immediate revocation of bearer tokens (an `authz_version` claim or per-request introspection).
- A hosted IdP or a second identity system.

## Design

```mermaid
flowchart LR
  subgraph clients["clients"]
    browser["browser on *.apps"]
    mobile["Flutter app"]
    cli["CLI / script"]
    caller["calling service"]
  end
  google[("Google OIDC")]
  subgraph ash1["cluster ash1"]
    traefik["Traefik<br/>auth-forward-auth middleware"]
    subgraph authns["namespace auth"]
      auth["insaeng-auth-service<br/>better-auth: Google, sessions, jwt,<br/>oauth-provider, device, admin"]
    end
    app["app (resource server)<br/>@insaeng/auth: JWT + Cedar"]
    kube["Kubernetes API<br/>App and Client resources"]
    pg[("CNPG postgres<br/>database auth")]
  end
  browser -- "session cookie" --> traefik
  traefik -- "GET /verify" --> auth
  traefik -- "Bearer JWT" --> app
  mobile -- "code + PKCE" --> auth
  cli -- "device code" --> auth
  mobile -- "Bearer JWT" --> traefik
  cli -- "Bearer JWT" --> traefik
  caller -- "client_credentials, private_key_jwt" --> auth
  caller -- "Bearer JWT, in cluster" --> app
  auth -- "sign in" --> google
  auth -- "poll, write status" --> kube
  auth --> pg
  app -. "JWKS" .-> auth
```

### Pattern

Auth is an OAuth 2.1 authorization server, and every app is a resource server that accepts only an access token for itself. Each client type uses its standard grant:

| Client | How it gets a token | Credential it holds |
| --- | --- | --- |
| Browser on `*.apps` | The gate swaps the session cookie for a JWT on every request (a backend-for-frontend at the edge, the phantom-token pattern) | HttpOnly session cookie only |
| Flutter app | Authorization code + PKCE as a public client ([RFC 8252](https://www.rfc-editor.org/rfc/rfc8252)) | Rotating refresh token |
| CLI, script | Device authorization grant ([RFC 8628](https://www.rfc-editor.org/rfc/rfc8628)) as a public client | Rotating refresh token |
| Service | Client credentials, authenticated with `private_key_jwt` ([RFC 7523](https://www.rfc-editor.org/rfc/rfc7523)) | Its own private key |

Apps never see a cookie or a refresh token, and they verify the same JWT whichever path minted it. Bearer requests also pass the gate when they come through Traefik. A service calling another inside the cluster goes straight to it.

### Access token

- Header `typ: at+jwt`, EdDSA, signed by better-auth's `jwt` plugin. Keys live in the database and rotate with a grace period, and apps refetch the JWKS on an unknown `kid`.
- Claims: `iss` = `https://auth.apps.jaewonyang.com`; `aud` = the app's resource URL, `https://<host>`; `sub` = the user ID or the service's client ID; `client_id` when an OAuth client asked for it; `roles` = the subject's role names on that app; and `email` and `name` for users. `exp` is 5 minutes.
- One claims builder in the domain produces the claims for both the gate and the `oauth-provider` `customAccessTokenClaims` hook.

### Auth service (insaeng-auth-service)

- **Base:** created from insaeng-service-template with `pnpm bootstrap`. It is deployed as `auth` and keeps the template's layout, database flow and runtime contract.
- **better-auth 1.7.29**, pinned exactly, built in `data/sources/better-auth/` on the template's `pg` Pool, with these plugins:
  - Google sign-in (`openid email profile`).
  - The session cookie: `Domain=apps.jaewonyang.com`, HttpOnly, Secure, `SameSite=Lax`, 7 days rolling.
  - `jwt`, for EdDSA signing and the JWKS.
  - `@better-auth/oauth-provider`: code + PKCE (S256 only), rotating refresh tokens on `offline_access`, client credentials, `private_key_jwt`, and one resource per registered app.
  - `deviceAuthorization`, wired to the OAuth provider so device codes yield access tokens.
  - `admin`, for the admin role and bans.
- **Hexagonal fit:** better-auth is a data source like Postgres. The composition root passes its fetch handler, a plain `(Request) => Promise<Response>`, into `app/` to mount at `/api/auth/*`, so `app/` still imports only `domain/`.
- **Domain features:**
  - `registry`: App and Client entities, plus a sync use case that upserts, disables removed entries and reports conflicts.
  - `grants`: grant, revoke, list, roles-for-principal, and inert grants (grants whose role the app no longer defines).
  - `tokens`: the claims builder and a token-minter port.
  - `gate`: the `/verify` decision.
- **Users:** sign-up is open to any Google account and gives no access. `BOOTSTRAP_ADMIN_EMAILS` promotes verified emails to admin and never demotes. Admins grant user roles on the admin page; admin is not an app role.
- **Pages:** server-rendered Hono JSX on the auth host: `/login`, `/device` (code entry), `/account` (sign-out, signed-in devices), `/forbidden` and `/admin` (users and bans, grants, app and client sync status, inert grants). The first-party clients skip consent. Redirects are allowed only to `https://` URLs under `.apps.jaewonyang.com`.
- **Revocation:** sign-out, a ban and account deletion end the sessions and revoke the user's refresh tokens. The gate reads live sessions and grants on every request. A bearer token outlives a change by at most 5 minutes.

### App and Client resources

- **API:** the CRDs `App` and `Client`, `insaeng.jaewonyang.com/v1alpha1`, are namespaced and have a status subresource. They are defined in insaeng-platform `infrastructure/auth-crds/`.
- **`App`** (in `apps/<service>/auth-app.yaml`): `host`, `displayName` and `roles` (name and description). Its name is the app's slug and must be unique cluster-wide. Auth registers it as an OAuth resource at `https://<host>`.
- **`Client`:** `type` is `public` (the mobile app and the CLI, in `apps/auth/clients/`) or `service` (in the caller's `apps/<service>/`).
  - A public client lists its `redirectUris`, its grant types and the apps it may request.
  - A service client holds its public `jwks` and its `grants`, a list of `{app, roles}`. A service's access is therefore reviewed in Git, and its private key lives only in its own `<service>-env` SOPS Secret.
- **Sync:** auth lists both kinds every 30 seconds with `@kubernetes/client-node`, reconciles them into its tables and the OAuth provider, and writes `Ready`/`Conflict` conditions and the inert-grant count to each resource's status. A resource that Flux prunes is disabled, not deleted, so its grants come back if it returns.
- **Access:** auth's ServiceAccount token is mounted, and a ClusterRole lets it get and list both kinds and patch their status, nothing else. Local runs and tests use an in-memory registry behind the same port.

### Edge gate

- **Middleware:** `auth/forward-auth` in insaeng-platform, a Traefik `forwardAuth` to `http://auth.auth.svc.cluster.local/verify`.
  - `authRequestHeaders`: `Cookie`, `Authorization`, `Origin`, `Sec-Fetch-Site` and `Accept`.
  - `authResponseHeaders: [Authorization]`. Traefik replaces any client-sent value with the one `/verify` returns.
  - No `forwardBody`, so streaming is untouched, and `trustForwardHeader: false`.
  - An app's IngressRoute opts in with `auth-forward-auth@kubernetescrd`.
- **`GET /verify`:**
  1. Find the App by `X-Forwarded-Host`. An unknown or disabled App gets 403.
  2. A bearer token must verify with this App as `aud`, and is then passed on unchanged.
  3. A session cookie must belong to a live, unbanned user who holds at least one role on the App. A cookie-authenticated unsafe method must also pass the CSRF check: a matching `Origin`, or `Sec-Fetch-Site: same-origin`. The gate then mints a JWT.
  4. With no credential, HTML requests get a 302 to `/login` and everything else gets 401. With no role, HTML gets a 302 to `/forbidden` and everything else gets 403.
- **Exposure:** the auth host's IngressRoute answers a public `/verify` with 404, because the chart exposes only one port.
- **Cookie scope:** every `*.apps` app receives the session cookie, so only first-party apps may live under `*.apps`.

### `@insaeng/auth` (insaeng-service-config)

- **Why a package:** auth checks must not drift between services, so this is a deliberate exception to "no runtime kit" in [plans/platform/service-template.md](../platform/service-template.md). It is released with changesets like the config packages, and Dependabot carries fixes to every service.
- **`verifyAccessToken`:** jose 6 `createRemoteJWKSet`, checking `typ`, `iss`, `aud` and `exp`.
- **Cedar:** `@cedar-policy/cedar-wasm` 4.15.0, pinned exactly.
  - Each service keeps `authz/schema.cedarschema` and `authz/policies/*.cedar`, loaded and validated at start; a service with an invalid policy fails to start.
  - The principal is `User` or `Client`, with its roles as `Role` parents.
  - `authorize(action, resource)` evaluates in-process.
- **Hono middleware:** a route declares `security: [{ insaeng: ["notes:write"] }]` in its OpenAPI definition, and the scope is the Cedar action.
  - A route with no `security` is denied; `security: []` makes it public.
  - Failures are problem+json 401 or 403.
  - The verified principal is set on the context.
- **Ownership:** a use case takes an `Authorizer` port defined in its own domain feature, and the composition root injects the package's adapter. Rules such as "only the owner deletes" are Cedar policies over resource attributes, and `domain/` still imports no framework.
- **`clientCredentials()`:** signs a `private_key_jwt` assertion and caches the token until shortly before it expires.
- **`testing`:** a local key, a JWKS and a token signer, so service tests need no auth server.

### Database

- The `auth` role and database already exist on the `postgres` cluster (platform #27).
- better-auth's own migrator is never run. `pnpm auth:schema` runs the better-auth CLI against an empty throwaway Postgres 18 and writes `schema/better-auth.sql`, marked `linguist-generated`, and CI fails when it is stale. Every plugin ticket re-runs it.
- From there the template flow applies: `pnpm db:diff`, a reviewed migration, Squawk, and node-pg-migrate at start.
- Hand-written tables: `registry_app`, `registry_app_role`, `registry_client` and `grant`, whose principal is a user or a client.

### Deployment (insaeng-platform)

- `apps/auth/` follows the chart README: namespace, `auth-env` SOPS Secret, OCIRepository, HelmRelease with the ServiceAccount token mounted, and the image policy. It adds RBAC, a `letsencrypt-prod` Certificate and the IngressRoute.
- `auth-env` holds `DATABASE_URL`, `BETTER_AUTH_SECRET`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` and `BOOTSTRAP_ADMIN_EMAILS`. The non-secret `BASE_URL` and `COOKIE_DOMAIN` go in the chart's `env`.
- `clusters/ash1/auth.yaml` depends on `postgres`, `cert-issuers`, `traefik` and `auth-crds`.
- The new tickets supersede platform #28–#30, which are closed as not planned when the new tickets are filed.

## Alternatives considered

- **Phantom tokens for every client:** opaque tokens everywhere, with the gate introspecting each request. Revocation would be immediate everywhere, but in-cluster service calls would hairpin through Traefik and every request would hit auth.
- **Each web app as its own OIDC client:** the most standard setup, but every app carries sign-in code and session storage. The edge gate does that work once for all browser apps.
- **Immediate revocation through an `authz_version` claim:** chosen in the first plan. It adds a cached check against auth to every app. Five-minute tokens, plus live checks at the gate, are enough.
- **A self-hosted IdP (Zitadel, Pocket ID, Authelia, Keycloak), or hand-rolled OAuth on arctic and jose:** an IdP is a second system and reverses the no-IdP decision. Hand-rolling means the most security-critical custom code. better-auth covers every grant needed.
- **A central app registry in auth's config:** every new app would edit two folders, a deleted app would stay registered, and the chart's env-only contract would carry a JSON blob. An `App` in the app's own folder is self-contained, and Flux prunes it.
- **Registering apps on the admin page:** least code, but the registry would not be in Git.
- **A watch-based informer instead of polling:** faster to react, but with reconnects and resync bookkeeping. A 30-second poll is enough for a handful of apps.
- **Service secrets in both SOPS files, or a hashed secret in the `Client`:** a shared secret either way. With `private_key_jwt`, only the caller holds anything secret.
- **Kubernetes ServiceAccount tokens as client assertions (workload identity):** the cleanest end state, with no key at all. But RFC 7523 needs `iss` = `sub` = the client ID, which ServiceAccount tokens don't meet. The relaxing [WIMSE draft](https://datatracker.ietf.org/doc/draft-ietf-wimse-workload-identity-practices/) isn't final, and better-auth doesn't support it.
- **Personal API keys (`@better-auth/api-key`):** one more credential type to issue, store and revoke. A device-code login with a refresh token covers scripts.
- **Copying the auth code into the template:** each service would own a copy, and a security fix would need a PR per service.
- **A hand-written role check or OPA instead of Cedar:** the owner chose Cedar, with its typed schema and policies kept in each app's repo.

## Ticket breakdown

| Ticket | Repo | Scope | Size | Depends on | Issue |
| --- | --- | --- | --- | --- | --- |
| T1 | auth-service | Create `insaeng-auth-service` from the template (public) and run `pnpm bootstrap auth-service` | bootstrap diff | [service-template#17](https://github.com/my-insaeng/insaeng-service-template/issues/17) | not filed |
| T2 | service-config | `@insaeng/auth` package: `verifyAccessToken` (jose, `typ`/`iss`/`aud`) and `testing` helpers (local key, JWKS, signer) | ~250 lines / 7 files | — | not filed |
| T3 | service-config | Cedar: load and validate `authz/` at start, principal entities from claims, `authorize()`, and the `Authorizer` adapter | ~280 lines / 7 files | T2 | not filed |
| T4 | service-config | Hono middleware: OpenAPI `security` scopes as Cedar actions, deny by default, `security: []` public, problem+json 401/403 | ~250 lines / 5 files | T3 | not filed |
| T5 | service-config | `clientCredentials()`: `private_key_jwt` assertion and a token cache | ~150 lines / 4 files | T2 | not filed |
| T6 | service-template | Adopt `@insaeng/auth`: drop `x-user-id`, add notes `authz/` (viewer, editor, owner-only delete), routes declare scopes, `Authorizer` port in `domain/notes/`; bootstrap also deletes the notes policies | ~280 lines / 8 files | T4 | not filed |
| T7 | platform | `App` and `Client` CRDs with status, in `infrastructure/auth-crds/`, plus a Flux Kustomization | ~200 lines / 4 files | — | not filed |
| T8 | auth-service | `data/sources/better-auth/`: the instance on the pool, Google sign-in, the session cookie, and new config vars | ~200 lines / 5 files | T1 | not filed |
| T9 | auth-service | `pnpm auth:schema` (CLI against a throwaway Postgres), the generated `schema/better-auth.sql`, its migration, and a CI staleness check | ~150 lines / 5 files | T8 | not filed |
| T10 | auth-service | Mount `/api/auth/*` through the composition root, with a sign-in and session test | ~200 lines / 4 files | T9 | not filed |
| T11 | auth-service | `/login`, `/account` (sign-out) and `/forbidden` pages, and the redirect allowlist | ~250 lines / 6 files | T10 | not filed |
| T12 | auth-service | `admin` plugin and the `BOOTSTRAP_ADMIN_EMAILS` promotion | ~150 lines / 4 files | T10 | not filed |
| T13 | auth-service | `domain/registry/`: App and Client entities, the registry port, and the sync use case (upsert, disable, conflicts, status), with fakes | ~280 lines / 7 files | T1 | not filed |
| T14 | auth-service | `schema/registry.sql`, its migration, and `data/registry/repo.ts` | ~220 lines / 5 files | T13 | not filed |
| T15 | auth-service | `data/sources/kubernetes/`: list `App` and `Client`, patch status; the 30-second poll in the composition root | ~250 lines / 6 files | T7, T14 | not filed |
| T16 | auth-service | `domain/grants/`: grant, revoke, list, roles-for-principal, and inert grants | ~250 lines / 6 files | T13 | not filed |
| T17 | auth-service | `schema/grants.sql`, its migration, and `data/grants/repo.ts` | ~200 lines / 5 files | T14, T16 | not filed |
| T18 | auth-service | `jwt` plugin (EdDSA, JWKS, rotation), the `domain/tokens/` claims builder, and the minter port and adapter | ~250 lines / 6 files | T9 | not filed |
| T19 | auth-service | `domain/gate/`: the `/verify` decision (App lookup, bearer or cookie, live roles, CSRF, redirects) | ~280 lines / 6 files | T16, T18 | not filed |
| T20 | auth-service | `GET /verify` route, plus the session-lookup and bearer-verify adapters (via `@insaeng/auth`) | ~220 lines / 5 files | T2, T10, T17, T19 | not filed |
| T21 | auth-service | `oauth-provider` plugin: resources from the registry, code + PKCE, refresh rotation, and `customAccessTokenClaims` through the claims builder | ~280 lines / 6 files | T17, T18 | not filed |
| T22 | auth-service | Client sync into the provider: public first-party clients that skip consent, and service clients with `private_key_jwt` and Git-declared grants | ~250 lines / 6 files | T15, T21 | not filed |
| T23 | auth-service | `deviceAuthorization` plugin on the provider, and the `/device` page | ~220 lines / 5 files | T21 | not filed |
| T24 | auth-service | Revocation: sign-out, a ban and account deletion revoke refresh tokens | ~150 lines / 4 files | T12, T21 | not filed |
| T25 | auth-service | Admin page: users and bans | ~250 lines / 5 files | T11, T12 | not filed |
| T26 | auth-service | Admin page: grants, app and client sync status, and inert grants | ~280 lines / 6 files | T17, T25 | not filed |
| T27 | platform | Deploy auth: `apps/auth/` per the chart README (ServiceAccount token on) and `clusters/ash1/auth.yaml` | ~200 lines / 7 files | T7, a `v*` image after T22 | not filed |
| T28 | platform | Expose auth: ClusterRole and binding, Certificate, IngressRoute with a 404 on public `/verify` | ~150 lines / 5 files | T27 | not filed |
| T29 | platform | `auth/forward-auth` middleware; close #28–#30 as superseded | ~60 lines / 2 files | T28 | not filed |
| T30 | platform | First-party `Client` resources for the mobile app and the CLI in `apps/auth/clients/` | ~60 lines / 3 files | T27 | not filed |
| T31 | platform | End-to-end proof in a scratch namespace with a temporary whoami app: gate redirects, 401 and 403, CSRF, bearer pass-through, code + PKCE and device flows by script, client credentials, revocation timing, and public `/verify` 404. Nothing committed; results on the issue | no code | T5, T23, T24, T29, T30 | not filed |

## Open questions

- **Mobile redirect URI:** a claimed `https` App Link / Universal Link or a private-use scheme. The owner decides this in the mobile sign-in plan, and T30 uses the answer.
- **Workload identity:** move service clients from `private_key_jwt` keys to ServiceAccount-token assertions once the WIMSE practice is final and better-auth accepts them. The owner revisits this then.
- **better-auth fit:** T21 and T24 confirm on 1.7.29 that `customAccessTokenClaims` can see the requested resource, and that a ban revokes OAuth refresh tokens. If either is missing, that ticket stops and proposes a split.
