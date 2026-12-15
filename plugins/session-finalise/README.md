# session-finalise

End-of-session housekeeping for Claude Code and other agents that read Agent Skills. One
checklist that **orchestrates the systems you already have** — the memory, handoff skill and
task trackers your agent already has, plus git — then cleans up after itself. It doesn't
reimplement memory or handoffs; it drives them.

Core principle: **preserve work before deleting anything, and confirm every irreversible step.**

## How to invoke

Two ways to start it, one skill:

- **Type `/session-finalise`** — runs the skill by name (full form:
  `/session-finalise:session-finalise`). Pass optional notes, e.g.
  `/session-finalise skip cleanup` or `/session-finalise write a handoff`.
- **Just say it** — the skill **auto-activates** when you signal a wrap-up ("let's
  wrap up", "we're done for today", "save state before I stop") or when loose ends are
  dangling (unsaved facts, uncommitted work, scratch files, stale worktrees, un-updated
  tracker tasks). Skills are model-invoked, so you don't have to remember the name.

## What it does

A **skippable** checklist — Claude proposes only the phases the session actually needs and lets
you drop any. The one rule that's actually a safety property: nothing is destroyed or discarded
before it's saved and confirmed, so cleanup only runs once anything it could destroy has already
been committed, stashed, or confirmed as discardable. See the skill
([`skills/session-finalise/SKILL.md`](skills/session-finalise/SKILL.md)) for the phase list and
its `references/` for how each phase works.

Output is terse by default, but **every confirmation prompt and irreversible-action warning
is written in full prose** — those are the moments you must read carefully.

## Install

```text
/plugin marketplace add sapran/cc-goodies
/plugin install session-finalise@cc-goodies
```

The skill is available on install (restart or `/hooks`/`/reload-plugins` to load it the first
time).

## Uninstall

```text
/plugin uninstall session-finalise@cc-goodies
```

This plugin writes **nothing outside its own directory** — no `settings.json` edits, no
config files, no durable external state — so there is no dedicated `/…-uninstall` to run.
`/plugin uninstall` removes it completely (same as `voice-notify`).

## Other agents

The skill follows the [Agent Skills](https://agentskills.io) format and requires no
Claude-Code-only tool, so it also runs in other agents that read that format.

**Install:** copy `skills/session-finalise/` from this plugin into the agent's skills
directory. `~/.agents/skills/` is read by Codex CLI, OpenCode and omp.

**Uninstall:** delete the copied `session-finalise/` folder.

| Agent | Start it by name |
|---|---|
| Claude Code | `/session-finalise` |
| omp | `/skill:session-finalise` |
| Codex CLI | `$session-finalise` |
| OpenCode | `@session-finalise` |

Codex CLI 0.176.0 and later does not show skill descriptions to the model by default, so
there the skill starts reliably only when you name it.

## Requirements

- **`git`** — the Orient and Commit/stash phases shell out to it.
- The agent's **memory** and a **handoff skill** (e.g. `remember`) are used if present, but are
  not hard dependencies — without memory the skill proposes a line for your `AGENTS.md` or
  `CLAUDE.md`, and without a handoff skill it drafts the handoff and asks before saving it.
- Cross-platform — no macOS-only tooling.

## License

MIT © Volodymyr Styran
