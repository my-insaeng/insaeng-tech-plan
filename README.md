# insaeng-tech-plan

## Purpose

This repo is where insaeng tech planning happens. A plan is written and agreed on here before any tickets are filed in the code repos.

## Layout

Each plan is one file at `plans/<area>/<slug>.md`. The slug is kebab-case with no number or date prefix, for example `plans/auth/session-refresh.md`.

The seeded area folders are:

- [`agent`](plans/agent/)
- [`auth`](plans/auth/)
- [`infra`](plans/infra/)
- [`mobile`](plans/mobile/)
- [`platform`](plans/platform/)

A new area folder is added when a plan needs one.

## Lifecycle

A plan's status is one of `Draft`, `Accepted`, `Done` or `Superseded by <link>`.

- A plan opens in a PR as `Draft`.
- It is set to `Accepted` before the PR merges.
- It becomes `Done` when its tickets ship, or `Superseded by <link>` when a later plan replaces it.

Old plans are never deleted.

## Starting a plan

Copy [TEMPLATE.md](TEMPLATE.md) to `plans/<area>/<slug>.md`.
