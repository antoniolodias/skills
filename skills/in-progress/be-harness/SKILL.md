---
name: be-harness
description: Build a throwaway test UI that triggers what was built in the backend, happy and error paths, with plain explanations of what each interaction proves. Replaces curl and terminal testing.
argument-hint: "Scope: a PR, commit, ticket, or blank for the current branch changes"
disable-model-invocation: true
---

The user is learning backend development. Build them a harness: a page where they click through what the BE does, see results, and understand why each scenario exists. It is throwaway and follows no repo patterns, but must be easy to delete and easy to come back to.

Never commit. Never run installs; if a dependency is missing, give the exact command and wait.

## 1. Scope

Default: the current branch's changes against the main branch. If the user names a PR, commit or ticket, use that. Read the diff, routes, tools, specs and any spec under `.scratch/`.

## 2. Propose scenarios, then stop

List the scenarios that best explain what was built. Not every endpoint, the set that teaches the most. For each:

- title
- what we built and why (plain)
- what it proves
- expected result
- kind: `happy`, `real error` (bad input, bad auth, stale state), or `injected fault` (stub or msw returning 500, timeout). Only add faults for failures input can't reach.
- placement: `standalone` (needs nothing from the FE, lives on its own route) or `in-flow` (needs UI state such as selected business unit, store, permissions, chat context, so it mounts inside the real flow). Default standalone. Give the reason for every in-flow.

Wait for the user to approve or edit the list. Do not build before that.

## 3. Where the code goes

Agent repos (`commerce-agents`): the harness goes into the agent's playground, which already has MC auth, permissions and the dev proxy.

Other repos: ask the user where to write it. Probably a single custom HTML file.

Harness files are reachable at `.scratch/<task-slug>/harness/` (a symlink, see below). Reuse the existing `.scratch/<task-slug>/` folder if there is one. It holds:

- the harness components
- `HARNESS.md`: scenarios, in-flow edits, how to run, how to remove

Wire into `agents/<name>/playground/src/`:

1. Detect the bundler first: `mc-scripts` playgrounds run Vite (check the dev console for `?v=` chunk URLs or `build-vite` in `mc-scripts/dist`), older ones webpack. Real files go in the git-excluded `src/harness/<task-slug>/` (Vite resolves symlinks to their real path, so `react` is not found from `.scratch`). `.scratch/<task-slug>/harness` is a symlink back to it, so there is nothing to sync. Add `agents/*/playground/src/harness/` to `.git/info/exclude` if missing. `tsc` includes the folder; run it, but it does not prove the bundler resolves imports, so tell the user to open the page and report any error.
2. A one-time `/harness` route in `routes.tsx`, marked `// HARNESS:`. It auto-discovers every `src/harness/*/index.tsx` and renders an index linking to each: `import.meta.glob("./harness/*/index.tsx", { eager: true })` on Vite, `require.context` on webpack (`require` does not exist on Vite). Cast `import.meta` locally if types are missing. Route patterns use `match.path`; link targets must use `match.url` (`match.path` holds the literal `:projectKey`). Hide the file with `git update-index --skip-worktree <file>`. Skip if already there. Adding a later task then touches no tracked file.
3. In-flow scenarios are the exception: they need `// HARNESS:` marked edits in tracked files. Keep them minimal. At the end list every tracked file touched (`git diff --stat`) and offer an optional local pre-commit guard that blocks `HARNESS:`.

Removal: delete the `.scratch` symlink (and the `src/harness/<task-slug>` folder to drop the code), `git update-index --no-skip-worktree` then `git checkout` the route file, revert any marked edits. Write these steps into `HARNESS.md`.

## 4. What the page has

Plain HTML and CSS, minimal. No Nimbus needed.

Controls must be easy to spot. Browser resets and the host app's CSS often strip native styling, so style them explicitly in one `<style>` block (or a scoped class) at the top of the harness. Never rely on defaults.

- **Buttons**: solid background, border, padding, `cursor: pointer`, visible hover and `:disabled` states. Primary (Run) filled with an accent color, secondary (Seed, Reset, Reload, Check health) outlined, destructive (Reset, remove) red outline. Keep buttons in a row, away from body text.
- **Inputs, selects, textareas**: 1px visible border, radius, padding, white background, a focus ring. Put a bold label above each, never inline in a sentence. Use `<select>` with `appearance: auto` if the custom arrow is unclear.
- **Checkboxes and toggles**: wrap in a `<label>` with a clear text, spaced from neighbours.
- **Groups**: put each control group (config actions, prompt + Run) in a `display: flex; gap` row with a light background box, so form areas look different from explanation text.
- **Status**: pill badges for kind and for pass/fail/not checked (green, red, grey).

Never let controls run into prose on one line (for example `harness-stale-attr Product Seed Reset Reload` as one string). Label each control and separate with spacing.

Per harness:

- **How to use** section at the top, in the UI, so no separate walkthrough is needed
- **Setup panel**: browser-checkable health (proxy up, agent service up, auth state), plus static "run this" notes for Vault and env vars
- **Seed and reset** buttons so scenarios are repeatable
- **Safety rails**: refuse non-local URLs, flag destructive scenarios

Per scenario card:

- title and kind badge (`happy` / `real error` / `injected fault`)
- plain explanation (what we built, why), with a collapsible technical version
- what this proves
- expected result
- run button
- request sent, as a copyable `curl`
- raw response: status, body, timing
- verdict: actual vs expected, pass or fail
- for streaming (SSE, AG-UI) runs: event by event timeline (tool calls, text chunks)
- side effects: read state back after the call via existing BE routes or a read-only CT query, else an MC link, else nothing if nothing is observable
- links to the spec files covering the same behavior

Requests: if the feature is UI-linked, use the same path the real UI uses. If API-only, use the most realistic path. Include a "send without auth / bad token" toggle where auth failure is a scenario.

Copy the wire format, never guess it. Before writing a request, find the repo's own integration test for that route (e.g. `agents/<name>/service/test/integration/*.spec.ts`) or the FE client that calls it, and mirror its body, headers and ids exactly.

Agent repos: `/chat` is not a plain AG-UI endpoint. It is a CopilotKit single-route runtime (`shared/node/mastra/src/create-route-chat.ts`) that answers 400 `Missing method field` to a raw body. Send `{ method: "agent/run", params: { agentId }, body: { threadId, runId, messages, tools: [], context: [], state: {}, forwardedProps } }`, plus the `X-Commerce-Agent-Id` header `AgentShell` sends. `agentId` is the Mastra agent id the UI uses (often not the folder name, e.g. intake is `intake-workflow`). A workflow suspend comes back as `RUN_FINISHED` with `outcome.interrupt`, not as text, so the timeline must show non-text event payloads.

Triggering real errors: a `real error` scenario that depends on external state (a stale config, a missing CT resource) must reproduce the exact condition the code reacts to. Say in the card what the trigger is and what it looks like when the trigger did not fire (e.g. "a cart was created: the stale attribute was ignored").

Seed everything the scenarios need. The harness, not the user, creates the state:

- **Find the real trigger first.** Unit tests that mock the external error (msw) prove nothing about what makes the real system return it, and walkthrough recipes may be unverified. Before proposing scenarios, state the trigger and how you know. If you can't confirm it, give the user one read-only check (e.g. a GraphQL Explorer query) and wait for the result. Known case: Product Search ignores an attribute name that never existed (`total: 0`, no error); `Unknown field` needs an attribute that was searchable and indexed, then deleted.
- **Seed in CT when needed.** Use the playground's Apollo client with `context: { target: GRAPHQL_TARGETS.COMMERCETOOLS_PLATFORM }`. Validate every mutation with the commercetools GraphQL validate tool first. Prefer variables over inline JSON string literals: inside a `gql` template literal `\"` collapses to `"` and breaks parsing at page load. After writing, parse each `gql` document as the runtime sees it (evaluate the template, then `graphql.parse`) with node. Create only isolated resources keyed `harness-<ticket>` (own Product Type, Product, etc.), never edit existing ones. Make seeding idempotent (read state, create what is missing).
- **Check OAuth scopes before seeding.** A playground token only has the scopes in `custom-application-config.mjs` `oAuthScopes`. If a seed mutation needs more (e.g. `manage_products`), add it as a `// HARNESS:` marked edit, do NOT `skip-worktree` it (hidden edits break `git pull` with no visible diff; keep it showing in `git status`), list it in HARNESS.md removal (`git checkout` the file), and tell the user to restart the playground dev server and log in again.
- **Indexed means a match, not "no error".** Seed a resource with a known value and wait until the probe finds it (`total >= 1`). "No error, total 0" is also what a never-existing field returns.
- **One activity log, always visible.** Seed steps, config changes, polling progress, errors and scenario verdicts all go to a single log in a sticky footer, with the current seed state. Never split logs across panels. Add hints for scope errors.
- **When the real system disproves the premise, stop building and report.** If a correctly seeded trigger does not produce the behavior the branch handles, that is a finding about the branch or ticket, not a harness bug. Compare the real error format from the ticket against what the code parses and what the tests mock, and tell the user.
- **One-click preparation.** Offer a single button that runs the whole seed chain (e.g. Seed then Make stale), plus the individual steps.
- **Wait for eventual consistency.** Search indexes lag. After a seed step, poll a probe query until the external system shows the target state, with live progress and a timeout.
- **Gate scenarios on the probe.** A scenario that needs seeded state checks the probe first and returns `inconclusive` ("click Seed") instead of running against the wrong state.
- **Show seed state** in its own panel (each resource present or missing, probe result) with Seed, multi-step transitions (e.g. Make stale), Check state and Reset everything. Reset deletes everything the seed created, including CT resources, and HARNESS.md says to run it before removing files.
- Seed writes are authorized by running this skill. Still flag them in the UI as writes to the logged-in project.

Agent flows are multi-step: the LLM router calls the workflow, which resolves customer, business unit, store and products in order, and can stop at any stage with its own question. Explain in the How to use section which stage the feature lives in and what the prompt must contain to reach it. Show the agent's final message and any interrupt as the first thing in the result, above the raw timeline. Put the shared prerequisites (customer, country, currency, business unit) in one global "context" input appended to every prompt, so the user types them once. When the run stops at an earlier stage (an interrupt with non-empty `missingFields` and no feature signal), the verdict is `inconclusive`, grey, naming the missing fields, never `fail`.

Re-read the branch right before building: `git log main..HEAD` may have moved since scoping. Never hardcode user-facing message text from memory. Prefer machine codes (error `code`, interrupt payload), and when text must be matched, copy it from the current source and point to that file in a comment.

Verdicts: a scenario only passes when the request itself succeeded (2xx, no `RUN_ERROR` in the stream) and then the feature-specific check holds. Never let "expected text is absent" pass on a failed request.

Deferred: a BE log tail.

## 5. Hand over

No self-verification pass. Tell the user:

- the URL to open and what to click first
- the files touched, tracked and untracked
- the removal steps

Writing style: short, direct, no em dashes, no AI tells. The user owns commits.
