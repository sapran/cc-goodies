## Why

`project-scope` and `gpt-search` are being discontinued. Remove them from the marketplace and its current documentation so users are not offered plugins the repository no longer ships or maintains.

## What Changes

- Delete the `project-scope` and `gpt-search` plugins, including their skills and commands.
- Remove both marketplace entries and bump the marketplace to `0.17.0`. Update the current plugin lineup in the root documentation and record the removal in a new changelog entry.
- Uninstall the Skillshare-managed `project-scope` skill from this Mac. Existing user settings and search caches are not migrated or deleted by the marketplace change.

## Capabilities

### Removed Capabilities

- `project-scope-skill-structure`: Remove all requirements for the retired project-scoping skill.
- `project-scope-token-reporting`: Remove all requirements for the retired skill's token reports.
- `gpt-search-plugin`: Remove all requirements for the retired Codex search plugin.

### Modified Capabilities

- `plugin-conformance`: Keep the shared command, skill, and marketplace guidelines without relying on the retired plugins as examples.
- `plugin-best-practice-audit`: Assess every registered plugin rather than a fixed lineup.

## Impact

- Deletes `plugins/project-scope/` and `plugins/gpt-search/` and updates `.claude-plugin/marketplace.json`, `README.md`, `CLAUDE.md`, and `CHANGELOG.md`.
- Leaves `statusline`, `voice-notify`, `git-guard`, `shell-guard`, `rtk-hook`, and `session-finalise` in the marketplace. `session-finalise` stays at `0.4.0` and is a skill with no alias command.
- Retires three published specs at archive. Dated audit reports, earlier changelog entries, and existing OpenSpec archives stay unchanged.
