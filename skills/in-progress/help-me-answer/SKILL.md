---
name: help-me-answer
description: Stuck on a grill question? Writes a briefing and hands you a command to open a mentor session in a new terminal that explains it, so the grill context stays clean.
argument-hint: "Number of the question you need help with, e.g. 3"
disable-model-invocation: true
---

The user is in the middle of a grilling session (`grill-me`, `grill-with-docs`) and can't answer a question because they lack the background. Don't explain it here: that spends the grill's context. Write a briefing and hand them a command that opens a separate mentor session.

## 1. Find the question

The argument is a question number. Find that question in this conversation, verbatim, with your recommended answer. If there is no argument, use the most recent question. If the number matches nothing, say so and stop.

## 2. Write the briefing

Write `.scratch/<slug>/help-q<N>.md` in the current repo. Reuse the grill's existing `.scratch/<slug>/` folder if there is one (`ls .scratch`), otherwise create one named after the ticket and topic. If `.scratch` is not git-ignored, say so in the reply.

Fill this template. Keep it short, the helper is a fresh session with no other context:

```markdown
# Help me answer question <N>

## The question
<verbatim, including options and the grill's recommended answer>

## Why it is being asked
<what the grill is trying to settle, which decision hangs on this answer>

## What the grill already knows
<decisions settled so far, facts found, in a few bullets>

## Where to look
<file paths, ticket keys, GLOSSARY.md / ADR paths. Reference, don't copy.>

## Your job
You are a mentor. The reader knows nothing about software development: don't assume any jargon, architecture or why this matters. Define every technical term the first time it appears, in one everyday clause. Use one analogy and carry it through.

Read-only: don't edit files, commit, or run project code. Investigate:
- the codebase: find how this repo already handles the same thing, and cite files
- Jira tickets (Atlassian MCP) and commercetools docs (docs MCP) when relevant
- the web for official docs on each option

Explain in this order, as scannable sections:
1. The question in plain words
2. Why it is being asked now
3. Each option: what it means, an example from this codebase, pros, cons
4. Docs links
5. Recommendation: one short paragraph, plus when the answer would change ("it depends on X")

If the grill's premise or recommendation looks wrong, say so. Then stop and invite follow-up questions. Don't quiz the reader first. The reader will give the final answer in the original grill session, not here.
```

Redact secrets and personal data, the file is a prompt. Don't duplicate content that lives in specs, ADRs, tickets or diffs, link to it.

## 3. Hand over the command

Reply with only this, using the absolute path to the briefing:

```bash
cd <repo root> && claude "Read <absolute path to help-q<N>.md> and follow it."
```

Tell the user to paste it in a new terminal tab, then come back to the grill and answer there. Don't launch anything yourself and don't explain the question here.
