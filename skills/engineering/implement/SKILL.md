---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

Implement the work described by the user in the spec or tickets.

Use /tdd where possible, at pre-agreed seams.

Run typechecking and single test files regularly, scoped to the package or files you touched. Never run repo-wide typecheck, tests, lint or build; in a monorepo use the package filter (e.g. `turbo --filter`, `pnpm --filter`, or a test path). At the end, run tests and typecheck only for affected packages and their dependents, not the whole repo. CI runs the full set.

Once done, use /code-review to review the work.

Commit your work to the current branch.
