# In Progress

Beta. These skills are public on purpose: try them and tell me what breaks. They're excluded from the plugin and the top-level README until they graduate to a stable bucket, they get no docs pages, and they can change or disappear without warning.

The plugin won't give you these. Install one directly:

```bash
npx skills@latest add mattpocock/skills --skill=<name>
```

- **[loop-me](./loop-me/SKILL.md)**: Grill yourself into implementable workflow specs over multiple sessions, using the current directory as a stateful workspace. User-invoked.
- **[writing-beats](./writing-beats/SKILL.md)**: Shape an article as a journey of beats, choose-your-own-adventure style. Pick a starting beat, write only that beat, then pivot to the next, until the article reaches a natural end.
- **[writing-fragments](./writing-fragments/SKILL.md)**: Grilling session that mines you for fragments (heterogeneous nuggets of writing) and appends them to a single document as raw material for a future article.
- **[writing-shape](./writing-shape/SKILL.md)**: Take a markdown file of raw material and shape it into an article paragraph by paragraph, arguing format choices at each step.
- **[claude-handoff](./claude-handoff/SKILL.md)**: Hand the current conversation off to a fresh background agent that picks up the work immediately, seeded with a handoff summary via `claude --bg`. User-invoked.
- **[setup-ts-deep-modules](./setup-ts-deep-modules/SKILL.md)**: Wire dependency-cruiser into a TypeScript repo so each package is a deep module: implementation hidden in subfolders, reachable only through its entry-point files, tests exercising it through those. User-invoked.
- **[software-factory](./software-factory/SKILL.md)**: Shared language for designing a software factory: the tasks it runs and the services it plugs into. Call it alongside a grilling session. User-invoked.
- **[chief-of-staff](./chief-of-staff/SKILL.md)**: Delegate the work to fresh subagents and remember what it taught you in a dated wiki, so the next session picks up the thread. User-invoked.
- **[perfect-docs](./perfect-docs/SKILL.md)**: The target state for a library's docs site: quick starts, Learn, Guides and Reference, one home per fact, concepts in learning-graph order, every code example checked against the source, every export covered, rigorous cross-links and redirects.
- **[walk-me-through](./walk-me-through/SKILL.md)**: Mentor-style walkthrough of a branch, commit, files or selection: what was built, why, and how to test it by hand via UI, curl or GraphQL. User-invoked.
- **[help-me-answer](./help-me-answer/SKILL.md)**: Stuck on a grill question? Writes a briefing and a command that opens a mentor session in a new terminal to explain it, keeping the grill context clean. User-invoked.
- **[strict-review](./strict-review/SKILL.md)**: Brutally honest code review of a branch or PR using 3 parallel specialist agents (security, tests, architecture). Findings reported inline only, nothing posted. User-invoked.
- **[be-harness](./be-harness/SKILL.md)**: Build a throwaway test UI that triggers what was built in the BE, happy and error paths, with plain explanations of what each interaction proves. User-invoked.
