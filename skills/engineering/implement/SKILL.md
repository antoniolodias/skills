---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

Implement the work described by the user in the spec or tickets.

If the user passes a ticket reference, fetch it (and its spec, if any) from the issue tracker and state its title before starting. If the reference is ambiguous, ask.

Call the Skill tool with "tdd" where possible, at pre-agreed seams.

Run typechecking and single test files regularly, scoped to the package or files you touched. Never run repo-wide typecheck, tests, lint or build; in a monorepo use the package filter (e.g. `turbo --filter`, `pnpm --filter`, or a test path). At the end, run tests and typecheck only for affected packages and their dependents, not the whole repo. CI runs the full set.

Once done, commit your work to the current branch.

Then call the Skill tool with "code-review" to review the work. Commit any fixes on top.
