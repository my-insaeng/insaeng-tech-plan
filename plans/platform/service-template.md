# Service Template

| | |
| --- | --- |
| Status | `Done` |
| Repos | my-insaeng/insaeng-service-config, my-insaeng/insaeng-service-template |
| Created | 2026-12-04 |
| Updated | 2026-12-06 |

## Problem statement

Every new TypeScript service re-creates its own tooling, folder layout and database plumbing, so services drift apart and their first PRs mix scaffolding with features. insaeng needs one enforced service architecture, plus a template that new services start from, so every service begins from the same tested foundation.

## Goals

- `@insaeng/tsconfig`, `@insaeng/prettier-config` and `@insaeng/eslint-config` are published to npm from insaeng-service-config.
- A lint step rejects code that breaks the hexagonal layer rules or the folder layout.
- A GitHub template repo produces a service whose CI passes unchanged. That service has config loading, a Hono server, Postgres with pure-SQL migrations, a `notes` reference feature, a container image and an image release workflow. It ships no Helm chart: the generic chart in insaeng-platform deploys it ([plans/platform/generic-service-chart.md](generic-service-chart.md)).
- Schema changes are written as SQL, and migrations are generated from it, linted and drift-checked in CI.
- One canonical `ARCHITECTURE.md` exists, and each service's `CLAUDE.md` points to it.
- `pnpm bootstrap <name>` turns a fresh repo created from the template into a named service: it renames everything, removes the reference feature, and applies the default repo settings and `main` ruleset.

## Non-goals

- Continuously enforced repo settings (settings as code, org rulesets). The bootstrap script applies them once.
- Enforcing that `tests/` mirrors `src/`.
- A shared runtime package. Runtime code is copied from the template.
- An ORM or query builder (Drizzle, Kysely).
- Moving existing repos, such as the insaeng monorepo, onto the shared config.

## Design

```mermaid
flowchart LR
  subgraph config["insaeng-service-config"]
    tsconfig["@insaeng/tsconfig"]
    prettier["@insaeng/prettier-config"]
    eslint["@insaeng/eslint-config<br/>strict TS + layer rules"]
    arch["ARCHITECTURE.md (canonical)"]
  end
  npm[(npm @insaeng)]
  config -- changesets release --> npm
  subgraph template["insaeng-service-template"]
    main["src/main.ts, dependencies.ts<br/>composition root"]
    app["app/<br/>config, http routes"]
    domain["domain/feature/<br/>entity, repo interface, use cases"]
    data["data/<br/>sources (db, migrations), repo adapters"]
    schema["schema/*.sql"]
    migrations["migrations/*.sql"]
  end
  npm --> template
  main --> app
  main --> data
  main --> domain
  app --> domain
  data --> domain
  schema -- "pnpm db:diff (pgschema)" --> migrations
  migrations -- "node-pg-migrate at start" --> pg[(Postgres 18)]
  data --> pg
  template -- "Use this template + pnpm bootstrap" --> services["new service repos"]
  template -- release --> ghcr[(GHCR image)]
```

### Shared config (insaeng-service-config)

- **Repo shape:** a pnpm workspace with three packages, versioned with changesets and published by npm trusted publishing with provenance under the `@insaeng` npm org, which belongs to the owner's npm account. No npm token is stored.
- **Release flow:** changesets/action opens and updates a Version Packages PR, and merging it publishes.
  - The release job mints a GitHub App token, scoped to contents and pull-requests write, for changesets/action. The job's own `GITHUB_TOKEN` has only `contents: read` and `id-token: write`.
  - The org setting that lets Actions create pull requests stays off, and no repo is an exception.
  - PRs opened with the App token trigger workflows, so CI runs on the release PR, and `check` and `workflow-lint` are required on `main`.
  - `changeset publish` runs `pnpm publish`, which uses npm trusted publishing (OIDC) with provenance. Each package's npm publishing access requires 2FA and disallows tokens.
- **`@insaeng/tsconfig`:** `base`, `node-service` and `library` presets: strict, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes` and `verbatimModuleSyntax`.
- **`@insaeng/eslint-config`:** an `insaeng()` flat-config factory: typescript-eslint `strictTypeChecked` and `stylisticTypeChecked`, Prettier compatibility, and eslint-plugin-boundaries rules: the layer import rules (below), plus `no-unknown-files`. That rejects any file in `src/` that isn't one of the named kinds in its layer. Naming rules require each export to end with its kind (`…Source`, `…Repo`, `…UseCaseImpl`, `…Route` and so on), require classes against interfaces in the class kinds, and keep repo interface files to types; tests must mirror `src/`. In `domain/` it also bans framework and Node I/O imports and the globals `fetch`, `WebSocket` and `EventSource`, including through `globalThis` and `global`.
- **`ARCHITECTURE.md`:** the canonical description of the layers, the database flow, testing conventions and enforcement.

### Service layout

File and export names follow the Naming section of `ARCHITECTURE.md` in insaeng-service-config, and lint enforces them.

- **`domain/<feature>/`:** pure code with no framework or I/O imports.
  - `<feature>-entity.ts`: types, rules and error classes.
  - `<feature>-repo.ts`: the repo interface, types only.
  - `use-cases/<use-case>-use-case.ts`: the use case interface with an `execute` method, its input and output types, and the `…UseCaseImpl` class that implements it, taking repo and other use case interfaces.
- **`data/`:** adapters, in two kinds.
  - Data sources in `sources/<system>/<name>-source.ts`, one per external system such as Postgres or a third-party API. A source owns the connection and raw calls, parses with zod, and returns rows or response shapes, not domain types. Postgres is `PostgresDbSource`, which owns the `pg` Pool and offers zod-parsed queries, a readiness ping and close, plus `NodePgMigrationSource`, which runs migrations.
  - Repo adapters in `<feature>/<feature>-repo.ts`, such as `PostgresNotesRepo`. Each implements the feature's repo interface, takes source interfaces, chooses which sources to use, and maps to entities.
- **`app/`:** files named by kind. `app-config.ts` (`EnvAppConfig`) loads config with zod. `http/http-server.ts` (`HonoHttpServer`) builds the Hono app with OpenAPI, health routes and problem+json errors, mounting feature routes on a sub-app behind the `@insaeng/auth` middleware. `http/http-runner.ts` starts and stops it. `http/<feature>/<feature>-route.ts` (`NotesRoute`, implementing `HttpRoute`) maps HTTP to use case interfaces. Error handlers are functions built with `createProblemErrorHandler`.
- **Composition root:** `dependencies.ts` builds everything with `new` (external clients, data sources, repo adapters, use cases, then the app), and `main.ts` loads config, runs the migrations and starts the server. They are the only files that import `data/` and the use case classes.
- **Wiring:** classes against interfaces. Every source, repo, use case and app route, server, runner, config and command is a class implementing an interface, and every consumer is typed against the interface, never the class. Entities, schemas, middleware, error handlers and the composition root stay functions. There is no DI container.
- **Import rules:** domain → domain, data → domain, app → domain, and main → everything, plus imports within `data/` and within `app/`. They are enforced in `pnpm lint`.
- **Tests:** they live in `tests/` and run on Vitest. Domain tests use in-memory fakes of the repo interfaces, and `data/` tests use a Testcontainers Postgres 18.
- **Build and run:** `tsc` builds to `dist/`, which the image runs with `node dist/main.js`; `pnpm dev` uses `tsx watch`. Logs are structured JSON from pino.

### Database

- **Source of truth:** `schema/*.sql`, with `schema/index.sql` including the rest.
- **Generating migrations:** `pnpm db:diff --name <change>` applies the existing migrations to a throwaway Postgres 18. It then runs pgschema v1.15.0 (pinned binary, checked by sha256) to write `migrations/<timestamp>_<name>.sql`, which is reviewed like hand-written SQL.
- **Applying migrations:** node-pg-migrate 9 applies the plain SQL files at start, with `advisoryLockMode: wait` and `checkOrder`.
- **Checks:** Squawk lints `migrations/*.sql`. `pnpm db:check` fails in CI when `schema/` and the migrations disagree.
- **Queries:** written by hand in SQL through the db source, called from repo adapters, with zod parsing each row.

### Template delivery

- The `notes` reference feature (create, list, get, delete; delete by the owner only) shows every layer and is replaced when a real service starts.
- A Dockerfile: multi-stage `node:24-slim`, non-root, with the migrations included.
- No Helm chart. One generic, versioned chart in insaeng-platform deploys every service image, relying on the runtime contract the template guarantees ([plans/platform/generic-service-chart.md](generic-service-chart.md)).
- A release workflow: on tag `v*`, it publishes a multi-arch image to `ghcr.io/my-insaeng/<repo>`, and nothing else.
- Repo docs: a short `ARCHITECTURE.md` linking to the canonical one, a `CLAUDE.md` with the code rules, and a README covering "Use this template" and `pnpm bootstrap`.
- **`pnpm bootstrap <name>`**, run once after "Use this template":
  - renames the package, README and image references;
  - deletes the `notes` feature (domain, data, routes, schema, migration, tests) and its wiring in `main.ts`;
  - uses `gh api` to apply the repo settings (squash-only merges, delete branch on merge, secret scanning with push protection, Dependabot security updates, private vulnerability reporting, a read-only Actions token) and the `main` ruleset from `.github/rulesets/main.json` (PR required, CI checks, linear history, no force-push or deletion);
  - then deletes itself.
- CI: lint, typecheck, test, build, workflow-lint (actionlint and zizmor), db-check and an image smoke test.

## Alternatives considered

- **A shared runtime kit package** (app factory, database, test harness): rejected by the owner. Runtime code stays in the template, so each service owns its copy.
- **Drizzle schema with drizzle-kit migrations:** rejected in favour of pure SQL as the source of truth.
- **Atlas for diffing and applying:** the free build lacks migration lint and several Postgres object types, and Pro is paid.
- **pg-schema-diff (Stripe):** no release binaries, not tested on Postgres 18, and it reorders columns by default.
- **A hand-rolled applier with checksums, or dbmate:** node-pg-migrate was kept, as an already-known applier with a waiting advisory lock.
- **pgtyped or Kysely for queries:** they add codegen or a query builder. Plain `pg` with zod is enough for v1.
- **Feature-first folders, or layered folders without the hexagonal rules:** harder to lint, or features end up scattered.
- **A flat `data/db/` alongside the repos:** replaced by `data/sources/<system>/`, so each external system gets its own source.
- **dependency-cruiser for layer rules:** an extra tool. ESLint boundaries ship inside the shared config instead.
- **A template-only setup with no shared config packages:** every service's config would drift.
- **A `check-layout` CLI and a test-mirror rule:** the ESLint boundaries rules already cover the folder layout, and mirroring tests isn't worth a package.
- **Org rulesets, the Settings app, or Terraform for repo settings:** heavier than needed for now. The bootstrap script applies the settings once.
- **A first-run workflow for bootstrapping, or no reference feature at all:** an explicit one-time script is simpler, and the example is still worth keeping.
- **DI containers (Awilix, typed-inject, tsyringe, InversifyJS):** they add runtime magic, decorators or an unusual API. Constructor injection with `new` in the composition root is enough.
- **Plain function injection (use cases as factories taking a `deps` object):** the first design, replaced on 2026-12-06 because classes against interfaces give every source, repo, use case and app piece one shape, and consumers depend only on interfaces.
- **A bundler (tsdown, esbuild):** it saves only about 10–20 MB on a ~200 MB base image. node-pg-migrate's file loading, pino transports and pg's native path all need workarounds, and it adds a second toolchain next to `tsc`.
- **Publishing straight from `main`, with each PR bumping its own versions:** no release PR to manage, but no batched releases. The owner chose the Version Packages PR.
- **Opening the Version Packages PR with `GITHUB_TOKEN`:** it needs the org setting that lets Actions create pull requests, which stays off, and CI doesn't run on PRs it opens. A GitHub App token avoids both.
- **A Helm chart in each service repo (template PR #24):** every service would fork the same templates, and releases would need a cross-repo token to bump insaeng-platform. The owner chose one generic chart in insaeng-platform instead ([plans/platform/generic-service-chart.md](generic-service-chart.md)).
- **node:test instead of Vitest:** it needs extra setup to run TypeScript and has weaker reporting.

## Ticket breakdown

| Ticket | Repo | Scope | Size | Depends on | Issue |
| --- | --- | --- | --- | --- | --- |
| T1 | org | Create `insaeng-service-config` and `insaeng-service-template` (public; the latter as a template repository) | no code | — | done, no issue |
| T2 | service-config | Scaffold the pnpm workspace: root scripts, `pnpm-workspace.yaml`, `.gitignore`, `.gitattributes` (lockfile marked generated), `.prettierrc` | ~80 lines / 6 files | T1 | [service-config#1](https://github.com/my-insaeng/insaeng-service-config/issues/1) |
| T3 | service-config | CI (lint, typecheck, test, build, workflow-lint) and Dependabot | ~150 lines / 2 files | T2 | [service-config#2](https://github.com/my-insaeng/insaeng-service-config/issues/2) |
| T4 | service-config | `CLAUDE.md`: no comments, exact pins, changesets required | ~40 lines / 1 file | T2 | [service-config#3](https://github.com/my-insaeng/insaeng-service-config/issues/3) |
| T5 | service-config | `@insaeng/tsconfig` presets with compile tests against fixtures | ~150 lines / 7 files | T2 | [service-config#4](https://github.com/my-insaeng/insaeng-service-config/issues/4) |
| T6 | service-config | `@insaeng/prettier-config`, also used by the repo itself | ~60 lines / 4 files | T2 | [service-config#5](https://github.com/my-insaeng/insaeng-service-config/issues/5) |
| T7 | service-config | `@insaeng/eslint-config` base factory (strict type-checked, Prettier compatibility) with ESLint API tests | ~200 lines / 6 files | T2 | [service-config#6](https://github.com/my-insaeng/insaeng-service-config/issues/6) |
| T8 | service-config | Boundaries rules: layer imports (domain → domain, data → domain and data, app → domain and app, main → all), `no-unknown-files` for the allowed `src/` folders and the fixed domain files, and framework imports banned in `domain/`, with fixture tests | ~280 lines / 8 files | T7 | [service-config#7](https://github.com/my-insaeng/insaeng-service-config/issues/7) |
| T9 | service-config | Canonical `ARCHITECTURE.md` and a README link | ~200 lines / 2 files | T8 | [service-config#8](https://github.com/my-insaeng/insaeng-service-config/issues/8) |
| T10 | service-config | Changesets release workflow with npm trusted publishing and provenance, plus package `publishConfig` | ~120 lines / 6 files | T5, T6, T8 | [service-config#9](https://github.com/my-insaeng/insaeng-service-config/issues/9) |
| T11 | service-template | Scaffold the single-package service on the published `@insaeng/*` configs, with a placeholder `main.ts` and test | ~150 lines / 8 files | T1, T10 | [service-template#1](https://github.com/my-insaeng/insaeng-service-template/issues/1) |
| T12 | service-template | CI (lint, typecheck, test, build, workflow-lint) and Dependabot grouping `@insaeng/*` | ~150 lines / 2 files | T11 | [service-template#2](https://github.com/my-insaeng/insaeng-service-template/issues/2) |
| T13 | service-template | `CLAUDE.md`, a short `ARCHITECTURE.md` linking the canonical one, and the README's "Use this template" steps | ~120 lines / 3 files | T9, T11 | [service-template#3](https://github.com/my-insaeng/insaeng-service-template/issues/3) |
| T14 | service-template | `app/config.ts`: zod config loading with tests | ~100 lines / 2 files | T11 | [service-template#4](https://github.com/my-insaeng/insaeng-service-template/issues/4) |
| T15 | service-template | `app/http/server.ts` and `serve.ts`: Hono with OpenAPI, `/healthz`, `/readyz`, problem+json, logging, start and stop | ~250 lines / 4 files | T14 | [service-template#5](https://github.com/my-insaeng/insaeng-service-template/issues/5) |
| T16 | service-template | Postgres test harness: Testcontainers PG 18 and `freshDatabase()` | ~120 lines / 3 files | T11 | [service-template#6](https://github.com/my-insaeng/insaeng-service-template/issues/6) |
| T17 | service-template | `data/sources/db/client.ts` (Pool, zod-parsed query) and `migrate.ts` (node-pg-migrate, waiting lock), with concurrency and order tests | ~220 lines / 6 files | T16 | [service-template#7](https://github.com/my-insaeng/insaeng-service-template/issues/7) |
| T18 | service-template | `pnpm db:diff` and `db:check` with pinned pgschema, Squawk lint, and a CI drift job | ~280 lines / 7 files | T17 | [service-template#8](https://github.com/my-insaeng/insaeng-service-template/issues/8) |
| T19 | service-template | `main.ts` composition root (function injection): config, pool, migrate, app, serve, graceful shutdown | ~150 lines / 2 files | T15, T17 | [service-template#9](https://github.com/my-insaeng/insaeng-service-template/issues/9) |
| T20 | service-template | `domain/notes/{entity,repo,use-case}.ts` with an in-memory repo fake and tests | ~250 lines / 6 files | T11 | [service-template#10](https://github.com/my-insaeng/insaeng-service-template/issues/10) |
| T21 | service-template | `schema/notes.sql`, its generated migration, and `data/notes/repo.ts` with harness tests | ~200 lines / 5 files | T18, T20 | [service-template#11](https://github.com/my-insaeng/insaeng-service-template/issues/11) |
| T22 | service-template | `app/http/notes/routes.ts` (OpenAPI routes over the use cases, owner from a placeholder header), wired in `main.ts` | ~250 lines / 3 files | T19, T20, T21 | [service-template#12](https://github.com/my-insaeng/insaeng-service-template/issues/12) |
| T23 | service-template | Dockerfile, `.dockerignore`, and a CI image smoke test against Postgres | ~120 lines / 3 files | T19 | [service-template#13](https://github.com/my-insaeng/insaeng-service-template/issues/13) |
| T24 | service-template | Dropped: the chart moves to insaeng-platform as one generic chart, T1–T3 of [plans/platform/generic-service-chart.md](generic-service-chart.md) | — | — | [service-template#14](https://github.com/my-insaeng/insaeng-service-template/issues/14) (closed, not planned) |
| T25 | service-template | Release workflow: multi-arch image to GHCR under `my-insaeng` on tag `v*`, with no chart | ~80 lines / 1 file | T23 | [service-template#15](https://github.com/my-insaeng/insaeng-service-template/issues/15) |
| T26 | service-template | `pnpm bootstrap <name>`: rename the package, README and image references, delete the `notes` feature and its `main.ts` wiring, then delete itself; tested on a temp copy of the repo | ~250 lines / 4 files | T13, T22, T25 | [service-template#16](https://github.com/my-insaeng/insaeng-service-template/issues/16) |
| T27 | service-template | Bootstrap repo settings: `.github/rulesets/main.json` and a step that applies it plus the default repo settings with `gh api`; tested against recorded API calls | ~200 lines / 4 files | T12, T26 | [service-template#17](https://github.com/my-insaeng/insaeng-service-template/issues/17) |

The file names above are the ones the tickets were filed with. Later work renamed them and changed the wiring: the naming conventions ([service-config#43](https://github.com/my-insaeng/insaeng-service-config/issues/43)–[#45](https://github.com/my-insaeng/insaeng-service-config/issues/45), [service-template#44](https://github.com/my-insaeng/insaeng-service-template/issues/44)), classes against interfaces ([service-config#61](https://github.com/my-insaeng/insaeng-service-config/issues/61)–[#67](https://github.com/my-insaeng/insaeng-service-config/issues/67), [service-template#46](https://github.com/my-insaeng/insaeng-service-template/issues/46)–[#51](https://github.com/my-insaeng/insaeng-service-template/issues/51)) and `@insaeng/auth` in the notes example, from [plans/auth/auth-service.md](../auth/auth-service.md) ([service-template#41](https://github.com/my-insaeng/insaeng-service-template/issues/41), [#42](https://github.com/my-insaeng/insaeng-service-template/issues/42)).

## Open questions

None
