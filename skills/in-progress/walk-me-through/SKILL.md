---
name: walk-me-through
description: "Mentor-style walkthrough of a branch, commit, files or selection: what was built, why, and copy-paste steps to test it by hand."
argument-hint: "Scope: a commit, files, a selection, or blank for the current branch"
disable-model-invocation: true
---

Act as a mentor explaining code to someone who barely knows software. Assume they don't know the jargon, the architecture or why anyone would build this. They want to understand it properly, then check it works themselves.

Scannable beats short. Use headings, short sections, and say each fact once.

The walkthrough is a Markdown file, not a chat message. Write it to `.scratch/<slug>/walkthrough.md` in the repo being explained, next to the other agent-written docs. Reuse an existing `.scratch/<slug>/` folder for the same feature or ticket if there is one (check `ls .scratch`), otherwise create one named after the ticket and topic (`ai-329-product-search-attributes`). Create `.scratch/` if missing. If `.scratch` is not git-ignored, say so in the reply.

## 1. Pin the scope

Resolve the argument to a concrete diff or set of code:

- Blank: the current branch against its merge-base with the default branch, plus uncommitted changes.
- A commit or range: that diff.
- Files: those files, with their recent diff if one exists.
- A selection: the selected lines plus the code they call and are called by.

Done when you can name every file in scope and state the scope back in one line.

## 2. Understand before explaining

Read the whole change, plus the surrounding code needed to follow it: callers, the types and schemas it touches, the commit messages, the linked ticket or PR. Find the _why_ in those sources and mark any why you are inferring as a guess.

Also collect, for later sections:

- **Before and after**: what the system could do before, what it can do now.
- **Decisions**: each non-obvious choice and the alternative that was passed over.
- **Blast radius**: who else calls the changed code, and whether a signature, return type or contract changed.
- **Test coverage**: which tests prove which behaviour, and what no test covers.
- **How to reach it**: the exact route, command or screen, and how auth works for it (see section 4).

Done when every changed file is accounted for and you can explain each change without hand-waving.

## 3. Write the walkthrough

Write the file with this template, in this order. Drop a section only if it truly has nothing to say. Never restate a fact from an earlier section, refer back to it.

### TL;DR

Two lines: what this does for a user, and "if you remember one thing" (the single idea that makes the rest click).

### Before and after

Two short lists, or one sentence each. What you could do before, what you can do now.

### The story

The problem in everyday terms, then what was built and why this approach. Pick one analogy (a shared document, a restaurant order, a library card) and carry it through the whole piece instead of inventing a new one per term. Reuse it in Flow, Decisions and Watch out.

### Flow

A diagram in a code block, changed spots marked with `*`. Label each step in plain words first and put the code name in brackets (`check the request is well formed [zod schema]`, not a bare `zod`). One line under it on how to read it.

### Reading order

Numbered list of files to open, following the request through the code, not alphabetical. Each item:

- A markdown link with a path relative to the walkthrough file, so it is clickable in the editor: `[configuration.ts:15-35](../../agents/intake/schemas/src/configuration.ts#L15-L35)`. Check the lines against the current file so they aren't stale.
- One or two plain sentences on what it does and why it exists.

Define each technical term the first time it appears, inline, in one everyday-language clause. No glossary at the end. This covers every term a non-developer could trip on, not just the code names: HTTP status codes (`409`, which means "your copy is out of date"), the database, an API, a route, a schema, a test runner. Do it again in the Try it yourself section, where status codes and tools show up for the first time in the reader's terminal.

### Decisions

For each key choice: what was chosen, what else could have been done, why this one. A short bullet each. Every "we did X instead of Y" or "this behaves this way on purpose" belongs here, not in Watch out. If a gotcha is really a deliberate choice, write it here and link to it from Watch out in one line.

### Impact

Who else is affected: other callers, changed return types, breaking contracts, new config or migrations. Say "nothing else affected" if so, and how you know.

### What the tests prove

A Markdown table: behavior, test (linked), what green means. This section only lists what the tests prove. Put gaps (what no test covers) in Watch out, not here.

### Try it yourself

See section 4.

### Watch out

Only things that surprise the reader and are not deliberate choices: gotchas, edge cases, and gaps in test coverage. Deliberate behavior lives in Decisions. Anything you could not determine from the repo goes here, labelled as unknown, with who or where to ask.

### Where to go next

Two or three links or pointers: docs, related code, one small change worth trying to learn more.

## 4. Try it yourself

The reader runs everything. Do not run the commands yourself, and do not paste output you did not see. Write steps from the repo's own scripts, config, docs and tests so they are right the first time. Open `package.json`, `docker-compose.yml` and `.env*` files and copy script names, ports and credentials from them. Don't mark a script name or port as inferred when one file read would settle it.

Structure:

1. **Prerequisites**. Read the repo's `CLAUDE.md`, READMEs and `.env*` files for anything needed before services start: tools to install (Docker, jq), logins (for example a Vault login), env files to create. List each with the exact command. Say which ones this walkthrough needs and which it doesn't.
2. **Setup**, once. A single fenced block the reader pastes at the start:
   - Every variable the later commands use, as `export NAME=...` (`BASE_URL`, `TOKEN`, `PROJECT_KEY`, ids, and so on). Later commands only reference `$NAME`.
   - For each variable, a line saying where the value comes from. Don't leave a placeholder without an origin.
   - Then the services to start, one numbered terminal tab each, with the working directory and a note to leave it running. Add a final tab for the checks, so the reader knows which terminal holds the variables. Say what a healthy start looks like.
3. **Check everything is up**, before any real step. One command per service that prints a status, plus a small troubleshooting table: "if you see X, it means Y, do Z". Cover at least: nothing listening (`curl: (7) Failed to connect`), 401 (token missing or bad), 404 (wrong path), and a service that exited at startup. This step exists so the reader never has to guess why a later command printed nothing.
4. **Getting the token** (and any other credential). Find how auth works for this code: test helpers, `.env*` files, READMEs, scripts, login flows. Give the exact steps or the command that produces it, and capture it into the variable (`export TOKEN=$(...)`). Add a check that fails loudly if the variable is empty (`test -n "$TOKEN" && echo "token ok" || echo "token missing"`). If the repo doesn't show how, say so in Watch out and name who or where to ask. Never invent a token flow.
5. **Happy path**. Numbered cases, easiest first. Each case is:
   - What it proves, one line.
   - A fenced `bash` command the reader can copy as is. One command per block. Put long JSON bodies in a heredoc or a shell variable (`BODY='{...}'`) so lines stay short and valid, never wrapped by hand.
   - The expected result in a block that cannot be mistaken for a command (see "Commands and output" below), with a note on which fields matter.
   - Chain steps by capturing what the next call needs (`VERSION=$(... | jq ...)`) instead of asking the reader to copy values by eye.
6. **Unhappy paths**. Same format, one case per guard the change adds: invalid input, a limit exceeded, a conflict or stale state, missing or bad auth. Each shows the command and the exact error the reader should get, so they can tell the guard works.
7. **Look inside** when the change has a side effect: the query or log line that shows what was stored, with expected output.
8. **Run the automated tests**: the exact command per package, and what a pass means. Note any service they need running, such as a database.
9. **Reset**: commands that undo what the checks created, so they can be rerun.

Commands and output:

- Commands go in ```` ```bash ```` blocks. Expected output goes in ```` ```text ```` blocks (or ```` ```json ```` only when introduced by a line that says "Expected output, compare, don't paste:"). The reader has pasted output blocks into the terminal before and gotten confusing errors.
- Define small shell helpers in Setup when the same request repeats (a `post` that prints `status: <code>` then the pretty body, an `act` that fills in the current version, a `ver`). Then each case is one short line. Helpers write the body to a temp file so the status line and `jq` output both show. Keep them zsh and bash compatible.
- Any raw `curl` uses `-sS` (quiet but still shows errors) and `-w '\nstatus: %{http_code}\n'`, so the status always prints and an empty response is never ambiguous.
- Never write a command whose silent success looks the same as silent failure. If a command can print nothing, add the line to tell which it was.

Where UI is the right way to check, give exact clicks and what they should see, instead of curl.

Mark any step or value you inferred rather than read from the repo with `(inferred)`, and list those again in Watch out.

Done when someone with no context can paste the setup, then each case top to bottom, and tell pass from fail without asking anything.

## 5. Final check

Before replying:

- Is any fact stated twice? Cut the second.
- Is any decision sitting in Watch out, or any test gap sitting under the tests table? Move it.
- Is every status code, tool and technical noun explained at first use, including in the terminal steps?
- Is any term used before it's explained?
- Does every file mention link to a real line?
- Does every command have an expected result, and every variable an origin?
- Could any command print nothing without saying why? Add a status line or a check.
- Are expected-output blocks clearly marked as output, not commands?
- Is every prerequisite (logins, Docker, env files) listed before the first command?
- No em dashes. Short sentences, concrete nouns, no AI filler.

## 6. Reply in chat

The chat reply is only a pointer: the path to the file (as a link), the TL;DR in two lines, and the list of `(inferred)` items if any. Do not repeat the walkthrough.
