# Auth Service

| | |
| --- | --- |
| Status | `Accepted` |
| Repos | my-insaeng/insaeng-auth-service (new), my-insaeng/insaeng-service-config, my-insaeng/insaeng-service-template, my-insaeng/insaeng-platform |
| Created | 2026-12-04 |
| Updated | 2026-12-07 |

## Problem statement

insaeng has no way to authenticate users or authorize what they can do across its apps. Every app that needs to know who is calling, whether it is a browser app on `*.apps.jaewonyang.com`, the Flutter mobile app, a CLI or script, or another service, would otherwise build its own sign-in and permission checks. One shared auth service gives all of them a single identity, and gives every service one consistent way to declare per-route permissions.

## Goals

- A person signs in once with their Google account and is recognized by every insaeng app.
- Nobody can use an app until they are granted access to it, and the owner manages accounts and grants.
- Browser apps, the mobile app, CLIs and scripts, and services calling each other can all authenticate.
- Each service declares what a caller may do on each route in one consistent way, and anything undeclared is denied.
- Registering a new app or service with auth is a small, reviewed change next to its deployment.
- Removing someone's access takes effect within minutes.

## Non-goals

- Adding sign-in to specific clients, such as the mobile app, a CLI or the agent harness. Each does that in its own plan.
- Sign-in methods other than Google, such as passwords, passkeys or MFA.
- Instant revocation for every client.
- Long-lived personal API keys.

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
  browser -- "(1) sign in" --> auth
  browser -- "(2) session cookie" --> traefik
  mobile -- "(1) code + PKCE" --> auth
  mobile -- "(2) Bearer JWT" --> traefik
  cli -- "(1) device code" --> auth
  cli -- "(2) Bearer JWT" --> traefik
  caller -- "(1) client_credentials, private_key_jwt" --> auth
  caller -- "(2) Bearer JWT, in cluster" --> app
  traefik -- "gate: GET /verify" --> auth
  traefik -- "gate: Bearer JWT" --> app
  auth -- "sign in" --> google
  auth -- "poll, write status" --> kube
  auth --> pg
  app -. "JWKS" .-> auth
```

### Pattern

Auth is an OAuth 2.1 authorization server, and every app is a resource server that accepts only an access token for itself. In the diagram, each client (1) gets a credential from auth with its standard grant, then (2) calls the app with it:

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

- **Base:** created from insaeng-service-template with `pnpm bootstrap` and deployed as `auth`. It keeps the template's layout, naming, classes-against-interfaces rule, database flow and runtime contract.
- **better-auth 1.7.29** and `@better-auth/oauth-provider` 1.7.29, pinned exactly, built in one data source on the template's Postgres. A spike on 2026-12-06 confirmed each piece:
  - Google sign-in, and the session cookie on `apps.jaewonyang.com` through `crossSubDomainCookies`: HttpOnly, Secure, `SameSite=Lax`, 7 days rolling.
  - `jwt`: EdDSA keys in the database, an explicit `issuer`, and rotation with a grace period during which the JWKS keeps the old key.
  - `oauthProvider`: code + PKCE (S256), rotating refresh tokens on `offline_access`, client credentials with `private_key_jwt`, and per-client resources. A token is a JWT (`typ: at+jwt`, EdDSA, 5 minutes) only when the request names one `resource`.
  - `oauthDeviceAuthorization` from the provider package, not better-auth's own device plugin, so device codes yield the same JWTs.
  - `admin`, for the admin role and bans.
  - A small server-only `insaeng` plugin, unreachable over HTTP. It signs gate tokens with `typ: at+jwt`, which better-auth's `signJWT` API can't set, and replaces a service client's public keys in place.
- **Claims:** the provider's `extensions[].claims.accessToken` contributor sees the user, the client and the resource, and adds `roles`, `email` and `name` through the domain claims builder. `customAccessTokenClaims` doesn't see the client.
- **Hexagonal fit:** better-auth is a data source. Its HTTP handler and the `.well-known` discovery metadata are public routes, at `/api/auth/*` and at the host root.
- **Domain features:** `sessions` (the caller behind a session cookie), `redirects` (the post-sign-in redirect rule), `registry`, `grants`, `tokens`, `gate`, `users` (admin bootstrap, bans, the user list) and `devices` (a user's signed-in devices).
- **Auth's own callers:** auth is API-only. People reach it through a browser, and its JSON API authenticates them with the session cookie: a session middleware turns the better-auth session into a `Principal`, with `admin` as a role for admins. Use cases authorize through `@insaeng/auth` and Cedar like any other service, against auth's own `authz/` policies, and `createAuth` gets the local JWKS as `keys`. Auth has no bearer surface until an API client needs one.
- **Users:** sign-up is open to any Google account and gives no access. `BOOTSTRAP_ADMIN_EMAILS` promotes verified emails to admin and never demotes. Admins grant roles through the admin JSON API, and later the web UI; admin is not an app role.
- **No UI in the service:** sign-in, sign-out, the current session and device approval are better-auth's own endpoints under `/api/auth/*`. Auth adds JSON routes only for signed-in devices and admin (users and bans, grants, app and client sync status, inert grants), and blocks better-auth's built-in `/api/auth/admin/*` endpoints so admin actions always pass auth's Cedar checks. The screens are a separate web app on the same host, planned in T65. Until it ships, `/login` is a redirect endpoint that starts Google sign-in, and a person with no role gets a plain 403. First-party clients skip consent. Redirects are allowed only to `https://` URLs under `.apps.jaewonyang.com`.
- **Sign-in scope:** a mobile or CLI client requests every app it may use when it signs in, because a refresh can only narrow that list. A newly added app means signing in again.
- **Revocation:** a ban ends the user's sessions, and a database hook revokes their OAuth refresh tokens, which the provider doesn't do itself. Deleting an account cascades. Sign-out ends only that browser session. The gate reads live sessions and grants on every request, and a bearer token outlives a change by at most 5 minutes.

### App and Client resources

- **API:** the CRDs `App` and `Client`, `insaeng.jaewonyang.com/v1alpha1`, are namespaced and have a status subresource. They are defined in insaeng-platform `infrastructure/auth-crds/`.
- **`App`** (in `apps/<service>/auth-app.yaml`): `host`, `displayName` and `roles` (name and description). Its name is the app's slug and must be unique cluster-wide. Auth registers it as an OAuth resource at `https://<host>`.
- **`Client`:** `type` is `public` (the mobile app and the CLI, in `apps/auth/clients/`) or `service` (in the caller's `apps/<service>/`).
  - A public client lists its `redirectUris`, its grant types and the apps it may request.
  - A service client holds its public `jwks` and its `grants`, a list of `{app, roles}`. A service's access is therefore reviewed in Git, and its private key lives only in its own `<service>-env` SOPS Secret.
- **Sync:** every 30 seconds auth lists both kinds with `@kubernetes/client-node` and reconciles them into the OAuth provider's own tables, which serve as the registry.
  - An App becomes a provider resource identified by `https://<host>`, with no trailing slash and a 5-minute token lifetime. Its roles go in auth's own `app_role` table.
  - A Client becomes a provider client whose `client_id` is the Client's name, so services, the mobile app and the CLI can hard-code it. It is linked to the resources of the apps it may request. A service client's public keys change in place through the `insaeng` plugin, which keeps its tokens.
  - A removed App or Client is disabled, never deleted, because deleting a client cascades to its tokens and consents. It comes back with its grants if it returns.
  - Writes go through the provider's admin API as a system user with no sign-in method. `clientPrivileges` and `resourcePrivileges` allow only that user's id, and clients carry a fixed `clientReference` so no person owns them. Each write looks up first, then creates or updates.
  - Auth writes `Ready`/`Conflict` conditions and the inert-grant count to each resource's status.
- **Access:** auth's ServiceAccount token is mounted, and a ClusterRole lets it get and list both kinds and patch their status, nothing else. Local runs and tests use an in-memory registry behind the same repo interface.

### Edge gate

- **Middleware:** `auth/forward-auth` in insaeng-platform, a Traefik `forwardAuth` to `http://auth.auth.svc.cluster.local/verify`.
  - `authRequestHeaders`: `Cookie`, `Authorization`, `Origin`, `Sec-Fetch-Site` and `Accept`.
  - `authResponseHeaders: [Authorization]`. Traefik replaces any client-sent value with the one `/verify` returns.
  - No `forwardBody`, so streaming is untouched, and `trustForwardHeader: false`.
  - An app's IngressRoute opts in with `auth-forward-auth@kubernetescrd`.
- **`GET /verify`:**
  1. Find the App by `X-Forwarded-Host`. An unknown or disabled App gets 403.
  2. A bearer token must verify with this App as `aud`, and is then passed on unchanged.
  3. A session cookie must belong to a live, unbanned user who holds at least one role on the App. A cookie-authenticated unsafe method must also pass the CSRF check: a matching `Origin`, or `Sec-Fetch-Site: same-origin`. The gate then mints a JWT with the `insaeng` plugin's signer.
  4. With no credential, HTML requests get a 302 to `/login` and everything else gets 401. With no role, every request gets 403; the web UI (T65) adds a forbidden page for HTML.
- **Exposure:** the auth host's IngressRoute answers a public `/verify` with 404, because the chart exposes only one port.
- **Cookie scope:** every `*.apps` app receives the session cookie, so only first-party apps may live under `*.apps`.

### `@insaeng/auth` (insaeng-service-config)

- **Why a package:** auth checks must not drift between services, so this is a deliberate exception to "no runtime kit" in [plans/platform/service-template.md](../platform/service-template.md). It is released with changesets like the config packages, and Dependabot carries fixes to every service.
- **Shape:** the package follows the service layout and its classes-against-interfaces rule. Its composition root, `createAuth({ jwksUrl, issuer, audience, authzDir })`, returns the auth repo plus the `VerifyAccessTokenUseCase` and `AssertCanUseCase` interfaces, each with an `execute` method.
- **Access-token verification:** jose 6 `createRemoteJWKSet`, checking `typ`, `iss`, `aud` and `exp`.
- **Layers:** each layer has one job.
  - The HTTP layer (`app/`) authenticates and requires every route to declare its permission. It receives only use case interfaces built in the composition root, never repos, so it can't skip a check. Lint bans `app/` imports of `*-repo.ts`.
  - Use cases make every authorization decision, once, with the resource when there is one. The same checks therefore apply to HTTP, queue, cron, webhook and MCP entry points.
  - Repos take the filters a use case derives, such as `{ ownerId }`, as plain data. They know nothing about callers or Cedar.
- **Route declarations:** a route declares `security: [{ insaeng: ["notes:delete"] }]` in its OpenAPI definition. The scope documents the Cedar action for clients and agents.
  - The middleware verifies the token, puts the `Principal` on the context, and answers 401 without one.
  - The app refuses to start if a route has no `security` entry. `security: []` makes a route public.
  - A `Forbidden` thrown by a use case becomes a problem+json 403.
- **`@insaeng/auth/domain`:** a subpath with no runtime dependencies. It holds `Principal`, `Forbidden`, `Unauthenticated` and the `AssertCanUseCase<Action, Resource>` and `VerifyAccessTokenUseCase` interfaces. The eslint config lets `domain/` import this subpath and nothing else from the package.
- **Use-case checks:** a use case takes `caller: Principal` in its input, and its impl class takes an `AssertCanUseCase` in its constructor. One Cedar-backed instance is built per service, and tests pass a fake.
  - **Existing resource:** load it through the repo, check the stored attributes with `assertCan.execute({ principal: caller, action: "notes:delete", resource: { type: "Note", owner: note.ownerId } })`, then act. The decision never uses attributes the client sent.
  - **Create:** nothing is loaded. The check uses the new resource's attributes, or its parent's.
  - **List:** the use case turns the caller into a repo filter, so authorization shapes the SQL and pagination stays correct.
  - **Not found vs forbidden:** a missing resource is a 404 before any check, and a denied read may also answer 404, so IDs can't be probed.
  - **Race-sensitive actions:** load, check and write share one transaction with the row locked, when the outcome must not change in between.
- **Cedar:** `@cedar-policy/cedar-wasm` 4.15.0, pinned exactly.
  - Each service keeps `authz/schema.cedarschema` and `authz/policies/*.cedar`, loaded and validated at start; a service with an invalid policy fails to start.
  - The principal is `User` or `Client`, with its roles as `Role` parents, and evaluation is in-process.
- **Typed actions:** the package's `insaeng-auth types` command generates `src/domain/authz/authz-entity.ts` from the Cedar schema: the union of actions and the resource shapes. A mistyped action or resource fails typecheck, and CI fails when the file is stale.
- **Client credentials:** `ClientCredentialsOauthSource` on `@insaeng/auth/client` signs a `private_key_jwt` assertion and caches the token until shortly before it expires. The spike confirmed it against the provider unchanged.
- **`testing`:** a local key, a JWKS and a token signer, so service tests need no auth server.

### Database

- The `auth` role and database already exist on the `postgres` cluster.
- better-auth's own migrator is never run. `pnpm auth:schema` runs the `auth` CLI (better-auth's CLI package since 1.5) against an empty throwaway Postgres 18 and writes `schema/better-auth.sql`, marked `linguist-generated`. CI fails when it is stale, and every plugin ticket re-runs it.
- From there the template flow applies: `pnpm db:diff`, a reviewed migration, Squawk, and node-pg-migrate at start.
- Hand-written tables: `app_role` (an app's roles) and `grant` (a user or client holding a role on an app). Apps and clients live in the provider's tables.

### Deployment (insaeng-platform)

- `apps/auth/` follows the chart README: namespace, `auth-env` SOPS Secret, OCIRepository, HelmRelease with the ServiceAccount token mounted, and the image policy. It adds RBAC, a `letsencrypt-prod` Certificate and the IngressRoute.
- `auth-env` holds `DATABASE_URL`, `BETTER_AUTH_SECRET`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` and `BOOTSTRAP_ADMIN_EMAILS`. The non-secret `BASE_URL` and `COOKIE_DOMAIN` go in the chart's `env`.
- `clusters/ash1/auth.yaml` depends on `postgres`, `cert-issuers`, `traefik` and `auth-crds`.

## Alternatives considered

- **Phantom tokens for every client:** opaque tokens everywhere, with the gate introspecting each request. Revocation would be immediate everywhere, but in-cluster service calls would hairpin through Traefik and every request would hit auth.
- **Each web app as its own OIDC client:** the most standard setup, but every app carries sign-in code and session storage. The edge gate does that work once for all browser apps.
- **Immediate revocation through an `authz_version` claim:** it adds a cached check against auth to every app. Five-minute tokens, plus live checks at the gate, are enough.
- **A self-hosted IdP (Zitadel, Pocket ID, Authelia, Keycloak), or hand-rolled OAuth on arctic and jose:** an IdP is a second system and reverses the no-IdP decision. Hand-rolling means the most security-critical custom code. better-auth covers every grant needed.
- **A central app registry in auth's config:** every new app would edit two folders, a deleted app would stay registered, and the chart's env-only contract would carry a JSON blob. An `App` in the app's own folder is self-contained, and Flux prunes it.
- **Registering apps on the admin page:** least code, but the registry would not be in Git.
- **A watch-based informer instead of polling:** faster to react, but with reconnects and resync bookkeeping. A 30-second poll is enough for a handful of apps.
- **Service secrets in both SOPS files, or a hashed secret in the `Client`:** a shared secret either way. With `private_key_jwt`, only the caller holds anything secret.
- **Kubernetes ServiceAccount tokens as client assertions (workload identity):** the cleanest end state, with no key at all. But RFC 7523 needs `iss` = `sub` = the client ID, which ServiceAccount tokens don't meet. The relaxing [WIMSE draft](https://datatracker.ietf.org/doc/draft-ietf-wimse-workload-identity-practices/) isn't final, and better-auth doesn't support it.
- **Personal API keys (`@better-auth/api-key`):** one more credential type to issue, store and revoke. A device-code login with a refresh token covers scripts.
- **Copying the auth code into the template:** each service would own a copy, and a security fix would need a PR per service.
- **Authorization in HTTP route middleware, with resource loaders:** declarative, but it covers only HTTP, so queue, cron, webhook and MCP entry points would need copies. It also can't shape list queries.
- **Checks in both the HTTP layer and the use cases:** the same action would be evaluated twice, once without a resource, so a policy on `resource.owner` would have to handle both.
- **Checks in repos:** a repo doesn't know the caller's intent, and its methods are shared by use cases and system jobs that have no caller.
- **A hand-written role check or OPA instead of Cedar:** the owner chose Cedar, with its typed schema and policies kept in each app's repo.
- **Auth's own app and client tables:** since 1.7 the provider has resources, clients and client–resource links with an admin API, so a second copy would need its own sync.
- **Deleting and re-creating a client to change its keys:** deleting cascades to its refresh tokens and consents.
- **Bearer tokens for auth's own JSON API, or admin-role checks without Cedar:** every caller is a browser session today, and checks outside Cedar would make auth the one service that authorizes differently.
- **Sign-out revoking every refresh token:** it would also sign the user out of the mobile app and CLIs. A ban does that.
- **better-auth's own `deviceAuthorization` plugin:** it issues better-auth sessions, not access tokens for an app.
- **Server-rendered pages in the auth service (Hono JSX):** UI code would live in a service and need a page kind in the shared lint. Screens belong in a separate web app on the same host (T65).

## Ticket breakdown

| Ticket | Repo | Scope | Size | Depends on | Issue |
| --- | --- | --- | --- | --- | --- |
| T1 | service-template | Bind use cases in the composition root and pass routes only the bound use cases, never repos | ~150 lines / 3 files | — | [service-template#41](https://github.com/my-insaeng/insaeng-service-template/issues/41) |
| T2 | service-config | eslint config: `app/` may not import `*-repo.ts` from `domain/`, with fixture tests | ~60 lines / 2 files | T1 | [service-config#27](https://github.com/my-insaeng/insaeng-service-config/issues/27) |
| T4 | service-config | `@insaeng/auth` package: `verifyAccessToken` (jose, `typ`/`iss`/`aud`) and `testing` helpers (local key, JWKS, signer) | ~250 lines / 7 files | — | [service-config#28](https://github.com/my-insaeng/insaeng-service-config/issues/28) |
| T5 | service-config | `@insaeng/auth/domain` subpath with no runtime dependencies: `Principal`, `Forbidden`, `Unauthenticated` and the use case interfaces (now `AssertCanUseCase` and `VerifyAccessTokenUseCase`) | ~120 lines / 4 files | T4 | [service-config#29](https://github.com/my-insaeng/insaeng-service-config/issues/29) |
| T6 | service-config | Cedar-backed authorization: load and validate `authz/` at start, principal entities from claims, in-process evaluation; split into the Cedar source and its wiring into the auth repo and `createAuth` | ~280 lines / 7 files | T5 | [service-config#30](https://github.com/my-insaeng/insaeng-service-config/issues/30), [#50](https://github.com/my-insaeng/insaeng-service-config/issues/50) |
| T7 | service-config | Hono middleware: token verify, `Principal` on the context, 401, startup refusal for routes without `security`, `Forbidden` as problem+json 403 | ~220 lines / 5 files | T5 | [service-config#31](https://github.com/my-insaeng/insaeng-service-config/issues/31) |
| T8 | service-config | `insaeng-auth types` command: action union and resource shapes from the Cedar schema into `src/domain/authz/authz-entity.ts`, with a `--check` mode for CI; split into the generator use case, the Cedar schema source and the command | ~200 lines / 5 files | T6 | [service-config#56](https://github.com/my-insaeng/insaeng-service-config/issues/56), [#57](https://github.com/my-insaeng/insaeng-service-config/issues/57), [#32](https://github.com/my-insaeng/insaeng-service-config/issues/32) |
| T9 | service-config | eslint config: `domain/` may import `@insaeng/auth/domain` and nothing else from the package, with fixture tests | ~80 lines / 3 files | T5 | [service-config#33](https://github.com/my-insaeng/insaeng-service-config/issues/33) |
| T10 | service-config | Client credentials (now `ClientCredentialsOauthSource` on `./client`): `private_key_jwt` assertion and a token cache | ~150 lines / 4 files | T4 | [service-config#34](https://github.com/my-insaeng/insaeng-service-config/issues/34) |
| T11 | service-template | Adopt `@insaeng/auth`: drop `x-user-id`; notes `authz/` (viewer, editor, owner-only delete) and generated types; routes declare `security`; use cases take `caller` and an `AssertCanUseCase`; list filters by caller; bootstrap also resets the policies and types; shipped as stacked PRs #58–#61 | ~280 lines / 8 files | T1, T2, T7, T8, T9; the class conversion (service-config#61–#67, service-template#46–#51) | [service-template#42](https://github.com/my-insaeng/insaeng-service-template/issues/42) |
| T12 | platform | `App` and `Client` CRDs with status, in `infrastructure/auth-crds/`, plus a Flux Kustomization | ~200 lines / 4 files | — | [platform#47](https://github.com/my-insaeng/insaeng-platform/issues/47) |
| T13 | service-config | Dropped when auth went API-only: a `page` app kind for Hono JSX pages | — | — | [service-config#76](https://github.com/my-insaeng/insaeng-service-config/issues/76) (closed, not planned) |
| T14 | service-config | eslint config: a class-only `job` app kind (`<name>-job.ts`, classes ending `Job`) | ~100 lines / 4 files | — | [service-config#77](https://github.com/my-insaeng/insaeng-service-config/issues/77) |
| T15 | service-template | HTTP server: public routes mounted outside authentication (health moves there), including handlers that aren't OpenAPI routes | ~150 lines / 4 files | — | [service-template#63](https://github.com/my-insaeng/insaeng-service-template/issues/63) |
| T16 | service-template | HTTP server: the composition root chooses the authentication middleware, so a service can replace bearer tokens | ~120 lines / 4 files | T15 | [service-template#64](https://github.com/my-insaeng/insaeng-service-template/issues/64) |
| T17 | auth-service | Create `insaeng-auth-service` from the template (public) and run `pnpm bootstrap auth-service`, by hand. Replaces the old T3 | bootstrap diff | T15, T16 | done by hand: [auth-service#2](https://github.com/my-insaeng/insaeng-auth-service/pull/2) |
| T18 | auth-service | Adopt the job kind: bump `@insaeng/eslint-config` | ~20 lines / 2 files | T14, T17 | done by Dependabot: [auth-service#1](https://github.com/my-insaeng/insaeng-auth-service/pull/1) |
| T19 | auth-service | Authz: Define auth's own Cedar schema and admin policies | ~240 lines / 5 files | T17 | [auth-service#3](https://github.com/my-insaeng/insaeng-auth-service/issues/3) |
| T20 | auth-service | Data: Add the better-auth data source | ~195 lines / 4 files | T17 | [auth-service#4](https://github.com/my-insaeng/insaeng-auth-service/issues/4) |
| T21 | auth-service | Scripts: Generate the better-auth database schema | ~250 lines / 6 files | T20 | [auth-service#5](https://github.com/my-insaeng/insaeng-auth-service/issues/5) |
| T22 | auth-service | App: Mount better-auth's endpoints as public routes | ~250 lines / 6 files | T21 | [auth-service#6](https://github.com/my-insaeng/insaeng-auth-service/issues/6) |
| T23 | auth-service | Domain: Resolve a signed-in caller from a session | ~240 lines / 5 files | T17 | [auth-service#7](https://github.com/my-insaeng/insaeng-auth-service/issues/7) |
| T24 | auth-service | Data: Look up sessions through better-auth | ~195 lines / 4 files | T20, T23 | [auth-service#8](https://github.com/my-insaeng/insaeng-auth-service/issues/8) |
| T25 | auth-service | App: Authenticate auth's JSON API with the session cookie | ~250 lines / 6 files | T19, T22, T24 | [auth-service#9](https://github.com/my-insaeng/insaeng-auth-service/issues/9) |
| T26 | auth-service | Domain: Add the post-sign-in redirect rule | ~150 lines / 3 files | T17 | [auth-service#10](https://github.com/my-insaeng/insaeng-auth-service/issues/10) |
| T27 | auth-service | App: Add the public /login redirect | ~195 lines / 4 files | T22, T26 | [auth-service#11](https://github.com/my-insaeng/insaeng-auth-service/issues/11) |
| T28 | auth-service | Domain: Add the users repo interface and admin bootstrap | ~240 lines / 5 files | T17 | [auth-service#12](https://github.com/my-insaeng/insaeng-auth-service/issues/12) |
| T29 | auth-service | Data: Read and update users through better-auth | ~150 lines / 3 files | T20, T28 | [auth-service#13](https://github.com/my-insaeng/insaeng-auth-service/issues/13) |
| T30 | auth-service | App: Promote bootstrap admins at start | ~195 lines / 4 files | T22, T29 | [auth-service#14](https://github.com/my-insaeng/insaeng-auth-service/issues/14) |
| T31 | auth-service | Data: Configure the OAuth provider | ~195 lines / 4 files | T21 | [auth-service#15](https://github.com/my-insaeng/insaeng-auth-service/issues/15) |
| T32 | auth-service | Data: Add device authorization | ~195 lines / 4 files | T31 | [auth-service#16](https://github.com/my-insaeng/insaeng-auth-service/issues/16) |
| T33 | auth-service | Data: Revoke OAuth refresh tokens when a user is banned | ~150 lines / 3 files | T31 | [auth-service#17](https://github.com/my-insaeng/insaeng-auth-service/issues/17) |
| T34 | auth-service | Domain: Add the registry entities and repo interfaces | ~240 lines / 5 files | T17 | [auth-service#18](https://github.com/my-insaeng/insaeng-auth-service/issues/18) |
| T35 | auth-service | Domain: Add the registry sync use case | ~150 lines / 3 files | T34 | [auth-service#19](https://github.com/my-insaeng/insaeng-auth-service/issues/19) |
| T36 | auth-service | Data: Add the server-only insaeng better-auth plugin | ~195 lines / 4 files | T31 | [auth-service#20](https://github.com/my-insaeng/insaeng-auth-service/issues/20) |
| T37 | auth-service | App: Store app roles | ~240 lines / 5 files | T34 | [auth-service#21](https://github.com/my-insaeng/insaeng-auth-service/issues/21) |
| T38 | auth-service | Data: Store apps and clients in the OAuth provider | ~150 lines / 3 files | T36, T37 | [auth-service#22](https://github.com/my-insaeng/insaeng-auth-service/issues/22) |
| T39 | auth-service | Data: Add the Kubernetes source | ~195 lines / 4 files | T17 | [auth-service#23](https://github.com/my-insaeng/insaeng-auth-service/issues/23) |
| T40 | auth-service | Data: Read the declared registry from Kubernetes | ~150 lines / 3 files | T34, T39 | [auth-service#24](https://github.com/my-insaeng/insaeng-auth-service/issues/24) |
| T41 | auth-service | App: Run the registry sync every 30 seconds | ~240 lines / 5 files | T35, T38, T40 | [auth-service#25](https://github.com/my-insaeng/insaeng-auth-service/issues/25) |
| T42 | auth-service | Domain: Add the grants entities and roles lookup | ~250 lines / 6 files | T34 | [auth-service#26](https://github.com/my-insaeng/insaeng-auth-service/issues/26) |
| T43 | auth-service | Domain: Grant, revoke and list grants | ~240 lines / 5 files | T19, T42 | [auth-service#27](https://github.com/my-insaeng/insaeng-auth-service/issues/27) |
| T44 | auth-service | App: Store grants | ~240 lines / 5 files | T37, T42 | [auth-service#28](https://github.com/my-insaeng/insaeng-auth-service/issues/28) |
| T45 | auth-service | Domain: Add the claims builder and token minter interface | ~240 lines / 5 files | T42 | [auth-service#29](https://github.com/my-insaeng/insaeng-auth-service/issues/29) |
| T46 | auth-service | Data: Add per-app roles to provider tokens | ~150 lines / 3 files | T31, T44, T45 | [auth-service#30](https://github.com/my-insaeng/insaeng-auth-service/issues/30) |
| T47 | auth-service | Data: Mint gate tokens with the insaeng plugin | ~195 lines / 4 files | T36, T45 | [auth-service#31](https://github.com/my-insaeng/insaeng-auth-service/issues/31) |
| T48 | auth-service | Domain: Resolve the gate's caller | ~240 lines / 5 files | T23, T34, T42 | [auth-service#32](https://github.com/my-insaeng/insaeng-auth-service/issues/32) |
| T49 | auth-service | Domain: Decide the gate's /verify outcome | ~150 lines / 3 files | T45, T48 | [auth-service#33](https://github.com/my-insaeng/insaeng-auth-service/issues/33) |
| T50 | auth-service | Data: Verify bearer tokens for the gate | ~150 lines / 3 files | T20, T48 | [auth-service#34](https://github.com/my-insaeng/insaeng-auth-service/issues/34) |
| T51 | auth-service | App: Add the public /verify and discovery routes | ~240 lines / 5 files | T22, T47, T49, T50 | [auth-service#35](https://github.com/my-insaeng/insaeng-auth-service/issues/35) |
| T52 | auth-service | Domain: List and revoke a user's signed-in devices | ~240 lines / 5 files | T17 | [auth-service#36](https://github.com/my-insaeng/insaeng-auth-service/issues/36) |
| T53 | auth-service | Data: Read devices from the provider's refresh tokens | ~150 lines / 3 files | T31, T52 | [auth-service#37](https://github.com/my-insaeng/insaeng-auth-service/issues/37) |
| T54 | auth-service | App: Add the signed-in devices JSON routes | ~195 lines / 4 files | T25, T53 | [auth-service#38](https://github.com/my-insaeng/insaeng-auth-service/issues/38) |
| T55 | auth-service | Domain: Add the admin user use cases | ~195 lines / 4 files | T19, T28 | [auth-service#39](https://github.com/my-insaeng/insaeng-auth-service/issues/39) |
| T56 | auth-service | App: Add the admin users JSON routes | ~195 lines / 4 files | T25, T29, T55 | [auth-service#40](https://github.com/my-insaeng/insaeng-auth-service/issues/40) |
| T57 | auth-service | App: Add the admin grants JSON routes | ~195 lines / 4 files | T25, T43, T44 | [auth-service#41](https://github.com/my-insaeng/insaeng-auth-service/issues/41) |
| T58 | auth-service | Domain: Read registry sync status and inert grants | ~150 lines / 3 files | T35, T42 | [auth-service#42](https://github.com/my-insaeng/insaeng-auth-service/issues/42) |
| T59 | auth-service | App: Add the admin registry JSON routes | ~195 lines / 4 files | T25, T58 | [auth-service#43](https://github.com/my-insaeng/insaeng-auth-service/issues/43) |
| T60 | platform | Deploy auth: `apps/auth/` per the chart README (ServiceAccount token on) and `clusters/ash1/auth.yaml` | ~200 lines / 7 files | T12, a `v*` image after T41 and T51 | [platform#49](https://github.com/my-insaeng/insaeng-platform/issues/49) |
| T61 | platform | Expose auth: ClusterRole and binding, Certificate, IngressRoute with a 404 on public `/verify` | ~150 lines / 5 files | T60 | [platform#50](https://github.com/my-insaeng/insaeng-platform/issues/50) |
| T62 | platform | `auth/forward-auth` middleware | ~60 lines / 2 files | T61 | [platform#51](https://github.com/my-insaeng/insaeng-platform/issues/51) |
| T63 | platform | First-party `Client` resources for the mobile app and the CLI in `apps/auth/clients/` | ~60 lines / 3 files | T60 | [platform#52](https://github.com/my-insaeng/insaeng-platform/issues/52) |
| T64 | platform | End-to-end proof in a scratch namespace with a temporary whoami app: gate redirects, 401 and 403, CSRF, bearer pass-through, code + PKCE and device flows by script (device approval through auth's endpoints), client credentials, ban revocation timing, and public `/verify` 404. Nothing committed; results on the issue | no code | T10, T32, T33, T51, T62, T63 | [platform#53](https://github.com/my-insaeng/insaeng-platform/issues/53) |
| T65 | tech-plan | Plan the web UI, in order: the deployment model for first-party web apps (in the cluster, on the API's host), a web UI template, then the auth UI (sign-in, device approval, account, forbidden, admin) over auth's JSON API | plans | T51, T54, T56, T57, T59 | [insaeng-tech-plan#15](https://github.com/my-insaeng/insaeng-tech-plan/issues/15) |

Filed during implementation, outside this breakdown:

- **Naming conventions** for files, exports and tests, with lint: [service-config#43](https://github.com/my-insaeng/insaeng-service-config/issues/43)–[#45](https://github.com/my-insaeng/insaeng-service-config/issues/45) and [service-template#44](https://github.com/my-insaeng/insaeng-service-template/issues/44).
- **Classes against interfaces** across `@insaeng/auth` 0.6.0, the eslint config and the template: [service-config#61](https://github.com/my-insaeng/insaeng-service-config/issues/61)–[#67](https://github.com/my-insaeng/insaeng-service-config/issues/67) and [service-template#46](https://github.com/my-insaeng/insaeng-service-template/issues/46)–[#51](https://github.com/my-insaeng/insaeng-service-template/issues/51). T11 waited on them.

## Open questions

- **Mobile redirect URI:** a claimed `https` App Link / Universal Link or a private-use scheme. The owner decides this in the mobile sign-in plan, and T63 uses the answer.
- **Workload identity:** move service clients from `private_key_jwt` keys to ServiceAccount-token assertions once the WIMSE practice is final and better-auth accepts them. The owner revisits this then.
