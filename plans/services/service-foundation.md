# Service foundation: shared config and service template

| | |
| --- | --- |
| Status | `Draft` |
| Repos | my-insaeng/insaeng-service-config, my-insaeng/insaeng-service-template |
| Created | 2026-12-04 |
| Updated | 2026-12-04 |

## Problem statement

Every new TypeScript service re-creates its own tooling, folder layout and database plumbing. That makes services inconsistent, and the first auth PRs mixed scaffolding, a database layer, a test harness and features into diffs of 800–1,300 hand-written lines that were too big to review. Before rebuilding auth or adding more services, insaeng needs one enforced service architecture and a template that new services start from, so that tickets stay small and single-purpose.

## Goals

- `@insaeng/tsconfig`, `@insaeng/prettier-config`, `@insaeng/eslint-config` and `@insaeng/check-layout` are published to npm from insaeng-service-config.
- A lint step rejects code that breaks the hexagonal layer rules or the folder layout.
- A GitHub template repo produces a service whose CI passes unchanged. That service has config loading, a Hono server, Postgres with pure-SQL migrations, a `notes` reference feature, a container image, a Helm chart and a release workflow.
- Schema changes are written as SQL, and migrations are generated from it, linted and drift-checked in CI.
- One canonical `ARCHITECTURE.md` exists, and each service's `CLAUDE.md` points to it.
- Each ticket stays within about 300 hand-written lines or 8 files, and CI warns when a PR goes over.

## Non-goals

- Repo settings and branch protection as code; that plan was dropped for now.
- Rebuilding auth on the template, and wiring `@insaeng/auth` into it.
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
    layout["@insaeng/check-layout"]
    arch["ARCHITECTURE.md (canonical)"]
  end
  npm[(npm @insaeng)]
  config -- changesets release --> npm
  subgraph template["insaeng-service-template"]
    main["src/main.ts<br/>composition root"]
    app["app/<br/>config, http routes"]
    domain["domain/feature/<br/>entity, repo, use-case"]
    data["data/<br/>db client, migrate, repos"]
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
  template -- "Use this template" --> services["new service repos"]
  template -- release --> ghcr[(GHCR image + chart)]
```

### Shared config (insaeng-service-config)

- **Repo shape:** a pnpm workspace with four packages, versioned with changesets and published by npm trusted publishing with provenance. No npm token is stored.
- **`@insaeng/tsconfig`:** `base`, `node-service` and `library` presets: strict, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes` and `verbatimModuleSyntax`.
- **`@insaeng/eslint-config`:** an `insaeng()` flat-config factory: typescript-eslint `strictTypeChecked` and `stylisticTypeChecked`, Prettier compatibility, and eslint-plugin-boundaries layer rules (below).
- **`@insaeng/check-layout`:** a CLI. Tests must mirror `src/`, apart from `tests/support/`. `src/` may contain only `domain/`, `data/`, `app/` and `main.ts`. Each `domain/<feature>/` may contain only `entity.ts`, `repo.ts` and `use-case.ts`.
- **`ARCHITECTURE.md`:** the canonical description of the layers, the database flow, testing conventions, enforcement and the size budget.

### Service layout

- **`domain/<feature>/`:** pure code with no framework imports.
  - `entity.ts`: types and rules.
  - `repo.ts`: the port interface.
  - `use-case.ts`: orchestration over the port.
- **`data/`:** adapters. `db/client.ts` is a `pg` Pool with zod-parsed rows, `db/migrate.ts` runs migrations, and `<feature>/repo.ts` implements the domain port.
- **`app/`:** `config.ts` loads config with zod. `http/server.ts` builds the Hono app with OpenAPI, `/healthz`, `/readyz` and problem+json errors. `http/<feature>/routes.ts` maps HTTP to use cases.
- **`main.ts`:** the composition root and the only file that imports `data/`. It builds the adapters, passes them into the use cases, and passes the use cases into `app/`.
- **Import rules:** domain → domain, data → domain, app → domain only, and main → everything. They are enforced in `pnpm lint`.
- **Tests:** `tests/` mirrors `src/`. Domain tests use in-memory port fakes, and `data/` tests use a Testcontainers Postgres 18.

### Database

- **Source of truth:** `schema/*.sql`, with `schema/index.sql` including the rest.
- **Generating migrations:** `pnpm db:diff --name <change>` applies the existing migrations to a throwaway Postgres 18. It then runs pgschema v1.15.0 (pinned binary, checked by sha256) to write `migrations/<timestamp>_<name>.sql`, which is reviewed like hand-written SQL.
- **Applying migrations:** node-pg-migrate 9 applies the plain SQL files at start, with `advisoryLockMode: wait` and `checkOrder`.
- **Checks:** Squawk lints `migrations/*.sql`. `pnpm db:check` fails in CI when `schema/` and the migrations disagree.
- **Queries:** written by hand in SQL in `data/` repos, with zod parsing each row.

### Template delivery

- The `notes` reference feature (create, list, get, delete; delete by the owner only) shows every layer and is replaced when a real service starts.
- A Dockerfile: multi-stage `node:24-slim`, non-root, with the migrations included.
- A Helm chart skeleton: Deployment, Service, ServiceAccount, probes, and `envFrom` an existing Secret.
- A release workflow: on tag `v*`, it publishes a multi-arch image to `ghcr.io/my-insaeng/<repo>` and the chart to `oci://ghcr.io/my-insaeng/charts`.
- Repo docs: a short `ARCHITECTURE.md` linking to the canonical one, a `CLAUDE.md` with the code rules, and a README covering "Use this template".
- CI: lint, typecheck, test, build, workflow-lint (actionlint and zizmor), db-check, an image smoke test, a chart check, and a warn-only PR-size job.

## Alternatives considered

- **A shared runtime kit package** (app factory, database, test harness): rejected by the owner. Runtime code stays in the template, so each service owns its copy.
- **Drizzle schema with drizzle-kit migrations:** rejected in favour of pure SQL as the source of truth.
- **Atlas for diffing and applying:** the free build lacks migration lint and several Postgres object types, and Pro is paid.
- **pg-schema-diff (Stripe):** no release binaries, not tested on Postgres 18, and it reorders columns by default.
- **A hand-rolled applier with checksums, or dbmate:** node-pg-migrate was kept, as an already-known applier with a waiting advisory lock.
- **pgtyped or Kysely for queries:** they add codegen or a query builder. Plain `pg` with zod is enough for v1.
- **Feature-first folders, or layered folders without the hexagonal rules:** harder to lint, or features end up scattered.
- **dependency-cruiser for layer rules:** an extra tool. ESLint boundaries ship inside the shared config instead.
- **A template-only setup with no shared config packages:** every service's config would drift.

## Ticket breakdown

| Ticket | Repo | Scope | Size | Depends on | Issue |
| --- | --- | --- | --- | --- | --- |
| T1 | org | Create `insaeng-service-config` and `insaeng-service-template` (public; the latter as a template repository) | no code | — | |
| T2 | service-config | Scaffold the pnpm workspace: root scripts, `pnpm-workspace.yaml`, `.gitignore`, `.gitattributes` (lockfile marked generated), `.prettierrc` | ~80 lines / 6 files | T1 | |
| T3 | service-config | CI (lint, typecheck, test, build, workflow-lint), Dependabot, and the warn-only PR-size job with a tested counter script | ~250 lines / 4 files | T2 | |
| T4 | service-config | `CLAUDE.md`: no comments, exact pins, tests mirror src, size budget, changesets required | ~40 lines / 1 file | T2 | |
| T5 | service-config | `@insaeng/tsconfig` presets with compile tests against fixtures | ~150 lines / 7 files | T2 | |
| T6 | service-config | `@insaeng/prettier-config`, also used by the repo itself | ~60 lines / 4 files | T2 | |
| T7 | service-config | `@insaeng/eslint-config` base factory (strict type-checked, Prettier compatibility) with ESLint API tests | ~200 lines / 6 files | T2 | |
| T8 | service-config | Layer rules: eslint-plugin-boundaries (app → domain only, data → domain, main → all) and framework imports banned in `domain/`, with fixture tests | ~250 lines / 8 files | T7 | |
| T9 | service-config | `@insaeng/check-layout` CLI (mirrored tests, allowed `src/` folders, fixed domain files, `tests/support` exemption) with fixture tests | ~280 lines / 8 files | T2 | |
| T10 | service-config | Canonical `ARCHITECTURE.md` and a README link | ~200 lines / 2 files | T8, T9 | |
| T11 | service-config | Changesets release workflow with npm trusted publishing and provenance, plus package `publishConfig` | ~120 lines / 7 files | T5, T6, T8, T9 | |
| T12 | service-template | Scaffold the single-package service on the published `@insaeng/*` configs, with a placeholder `main.ts` and test | ~150 lines / 8 files | T1, T11 | |
| T13 | service-template | CI (lint with `check-layout`, typecheck, test, build, workflow-lint, PR size) and Dependabot grouping `@insaeng/*` | ~180 lines / 2 files | T12 | |
| T14 | service-template | `CLAUDE.md`, a short `ARCHITECTURE.md` linking the canonical one, and the README's "Use this template" steps | ~120 lines / 3 files | T10, T12 | |
| T15 | service-template | `app/config.ts`: zod config loading with tests | ~100 lines / 2 files | T12 | |
| T16 | service-template | `app/http/server.ts` and `serve.ts`: Hono with OpenAPI, `/healthz`, `/readyz`, problem+json, logging, start and stop | ~250 lines / 4 files | T15 | |
| T17 | service-template | Postgres test harness: Testcontainers PG 18 and `freshDatabase()` | ~120 lines / 3 files | T12 | |
| T18 | service-template | `data/db/client.ts` (Pool, zod-parsed query) and `migrate.ts` (node-pg-migrate, waiting lock), with concurrency and order tests | ~220 lines / 6 files | T17 | |
| T19 | service-template | `pnpm db:diff` and `db:check` with pinned pgschema, Squawk lint, and a CI drift job | ~280 lines / 7 files | T18 | |
| T20 | service-template | `main.ts` composition root: config, pool, migrate, app, serve, graceful shutdown | ~150 lines / 2 files | T16, T18 | |
| T21 | service-template | `domain/notes/{entity,repo,use-case}.ts` with an in-memory repo fake and tests | ~250 lines / 6 files | T12 | |
| T22 | service-template | `schema/notes.sql`, its generated migration, and `data/notes/repo.ts` with harness tests | ~200 lines / 5 files | T19, T21 | |
| T23 | service-template | `app/http/notes/routes.ts` (OpenAPI routes over the use cases, owner from a placeholder header), wired in `main.ts` | ~250 lines / 3 files | T20, T21, T22 | |
| T24 | service-template | Dockerfile, `.dockerignore`, and a CI image smoke test against Postgres | ~120 lines / 3 files | T20 | |
| T25 | service-template | Helm chart skeleton with a lint, template and kubeconform CI job | ~200 lines / 7 files | T12 | |
| T26 | service-template | Release workflow: multi-arch image and OCI chart to GHCR under `my-insaeng` on tag `v*` | ~100 lines / 1 file | T24, T25 | |

## Open questions

- Repo settings and branch protection for the two new repos, now that the governance plan is dropped. The owner decides whether to set them by hand or bring governance back.
- When to start the auth-on-template plan, and how the old `@insaeng/auth` SDK design carries over. Owner.
- Whether the insaeng monorepo's `scripts/check-test-layout.mjs` should move to `@insaeng/check-layout`. Owner.
- Whether the `@insaeng` npm org is created under the owner's npm account or a shared one. Owner.
