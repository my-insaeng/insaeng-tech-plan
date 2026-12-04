# Plan-writing rules

Follow these rules whenever you write or update a plan.

- Start every plan from [TEMPLATE.md](TEMPLATE.md) and keep all of its sections: Problem statement, Goals, Non-goals, Design, Alternatives considered, Ticket breakdown, Open questions. Write "None" in a section that doesn't apply.
- Keep every section concise.
- Start Design with a system diagram in a mermaid block.
- Save each plan at `plans/<area>/<slug>.md`, with a kebab-case slug and no number or date. Use the closest existing area folder, or add a new area folder. Refer to plans by their path.
- In Ticket breakdown, keep each ticket to about 300 hand-written lines or 8 files and split anything bigger. List tickets in dependency order, and link each issue once it is filed.
- Keep Status and Updated current whenever a plan changes. Status is one of `Draft`, `Accepted`, `Done` or `Superseded by <link>`; keep it in a code span, because GitHub strips a bare `<link>`.
- Never delete a superseded plan: set its Status to `Superseded by <link>`, linking the plan that replaces it.
- Plans record design and decisions, not runbooks. Operational steps go in PR bodies.
