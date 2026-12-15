## Why

`session-finalise` (v0.3.1) was written for Claude Code alone, and several of its assumptions are
now out of date there too:

- **Commands are the older format.** Claude Code's plugin docs say "Commands are the older
  format, and skills supersede them for new work." A plugin skill is already started by the bare
  `/<name>` unless another command takes that name, and trailing text reaches it as
  `ARGUMENTS: <input>`. The `/session-finalise` alias command adds nothing.
- **The skill names Claude-Code-only tools and paths.** It tells the model to "use TodoWrite"
  (current Claude Code models get Task tools instead), to read the project's `MEMORY.md`, to
  delegate to the `remember` skill, and to check `.claude/settings*.json`. None of these exist in
  every harness.
- **The cleanup rule is obsolete.** It removes `~/.claude/projects/<worktree-path-slug>/` with
  each worktree. Claude Code's auto memory is per repository and shared across worktrees,
  transcripts expire by `cleanupPeriodDays`, and Claude Code locks the worktrees it creates. The
  harness owns that retention.
- **The README promises a fallback the skill lacks.** `README.md` says the handoff phase falls
  back when `remember` is absent; `references/handoff.md` has no fallback and forbids
  hand-writing.
- **The frontmatter is not portable.** The Agent Skills format
  (`agentskills.io/specification`) allows `name`, `description`, `license`, `compatibility`,
  `metadata` and `allowed-tools`. A top-level `version` is ignored by Claude Code and rejected by
  omp's Agent Plugins path.

Codex CLI, OpenCode and omp all read Agent Skills from `~/.agents/skills`. With the
Claude-Code-only names replaced by capability descriptions, the same skill runs in each of them.

## What Changes

- **Delete the `/session-finalise` alias command.** The skill is the only entry point; Claude Code
  users still type `/session-finalise`.
- **Describe harness capabilities, not one harness's names.** The task list, memory, handoff
  skill, subagents, worktree management and project MCP/plugin configuration are described by
  what they do; harness-specific names remain only as examples.
- **Handoff fallback.** With no handoff skill reachable, the phase drafts the handoff in the
  conversation and writes a file only after the user confirms the path.
- **Portable frontmatter.** The skill's `version` moves to `metadata.version`.
- **Memory fallback.** With no memory mechanism, the phase proposes adding each fact to the
  project's agent instruction file and edits it only after confirmation.
- **Confirmation means the user's answer.** An auto-approving harness mode or an unattended run is
  not confirmation; the skill reports proposed changes instead of making them.
- **Cleanup no longer deletes harness session records**, and removes harness-created checkouts
  with the harness's own command, never with `--force`.
- **README documents installation in other agents** (copy the skill folder into
  `~/.agents/skills/`), with its uninstall inverse.
- Plugin version `0.3.1` → `0.4.0`.

## Capabilities

### Modified Capabilities

- `session-finalise-skill-structure`: the memory phase covers harnesses with and without a memory
  mechanism; consent gates cover handoff-file writes and instruction-file edits and define
  confirmation; new requirements for capability-described harness features, the handoff
  fallback, and the skill as the plugin's only entry point.
- `plugin-conformance`: the alias-command scenarios drop `/session-finalise`; a skill may declare
  its version as `metadata.version`.

## Impact

- **Removed** `plugins/session-finalise/commands/session-finalise.md`.
- **Skill** `plugins/session-finalise/skills/session-finalise/SKILL.md`: frontmatter `version` →
  `metadata.version: "0.4.0"`; body reworded to capability terms; new confirmation gate. The
  `description` is unchanged.
- **References** `references/memory.md`, `references/handoff.md`, `references/cleanup.md`,
  `references/orient.md`, `references/trackers.md`: capability wording, memory and handoff
  fallbacks, cleanup rule.
- **Docs** `plugins/session-finalise/README.md` (invocation, install in other agents,
  requirements); repo `CLAUDE.md` (plugin kind, alias-command example).
- **Manifest** `plugins/session-finalise/.claude-plugin/plugin.json`: version `0.4.0`. The
  marketplace entry is unchanged; its version is bumped at release.
- No new dependency, file outside the plugin, hook or config. `/plugin uninstall` remains the
  complete revert in Claude Code; deleting the copied folder is the revert elsewhere.
