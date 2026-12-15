# Durable memory — reconciliation

First find what memory the harness gives this project: files it loads at session start (e.g. a `MEMORY.md` index),
a memory tool that can recall and save, or nothing.

**The harness has memory** → reconcile; do not author from a schema. Where it saves on its own,
most of the session is already captured. Judge two things:

- **What this session established that memory does not record** — decisions, gotchas,
  non-obvious config, user preferences worth persisting across sessions. Propose saving it.
- **What recorded memory is now stale** given what's observed on disk this session. Flag it and
  propose an update — don't leave reconciliation implicit.

Save through the mechanism the harness reads from: its memory tool if it has one, otherwise its
memory files.

**Authoring a new memory file** (file-based memory only): read an existing file elsewhere in
the project's memory store first and copy its exact frontmatter shape — don't assume a schema.
If the store has no existing file anywhere to copy from, use the harness's own standard memory
frontmatter (it already knows the shape) rather than fabricating an undocumented format or
refusing to save the fact.

**The harness has no memory** → propose adding each fact, as one short line, to the project's
agent instruction file — the one this harness loads (`AGENTS.md`, or e.g. `CLAUDE.md`). Edit it only after the
user confirms. If the project has no such file, list the facts in the final report and do not
create one. A confirmed edit is uncommitted work: take it through Commit / stash.

**Skip** anything already authoritative in code or git history — don't restate the repo.
