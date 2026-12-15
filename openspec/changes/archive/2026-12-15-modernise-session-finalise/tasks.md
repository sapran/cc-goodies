## 1. Single entry point, installable in any agent

- [x] 1.1 Delete `plugins/session-finalise/commands/session-finalise.md`
- [x] 1.2 Move the `SKILL.md` frontmatter `version` to `metadata.version: "0.4.0"`, leaving the
  `description` unchanged
- [x] 1.3 Bump `plugin.json` to `0.4.0`
- [x] 1.4 Update `README.md` (intro, How to invoke, Install, new Other agents section)
- [x] 1.5 Update repo `CLAUDE.md` (plugin kind; alias-command example)

## 2. Capability wording

- [x] 2.1 Reword the `SKILL.md` body in capability terms and add the confirmation gate
- [x] 2.2 Rewrite `references/memory.md` with the has-memory / no-memory split
- [x] 2.3 Update `references/cleanup.md`, `references/orient.md`, `references/trackers.md`

## 3. Handoff fallback

- [x] 3.1 Rewrite `references/handoff.md` with the draft-then-confirm fallback
- [x] 3.2 Update the `SKILL.md` Handoff section and the README Requirements

## 4. Verification

- [x] 4.1 Manifests parse as JSON; `commands/` is gone
- [x] 4.2 Frontmatter keys are only `name`, `description`, `metadata`; directory name equals
  `name`; `metadata.version` equals the `plugin.json` version; `description` is byte-identical
- [x] 4.3 No single-harness tool or path in the skill; harness names appear only beside `e.g.`;
  every referenced file exists
- [x] 4.4 `openspec validate modernise-session-finalise --strict` passes
- [x] 4.5 Scratch-repo run in omp: handoff fallback and memory proposal exercised, no state change — passed; the run used only its in-session todo list
- [x] 4.6 Scratch-repo run in Codex CLI: same expectations
- [x] 4.7 `claude plugins validate plugins/session-finalise` if `claude` is on PATH — not run: `claude` was not on PATH

## 5. Commit and archive

- [x] 5.1 Commit the change on `develop`
- [x] 5.2 Archive the change and check the published requirement and scenario counts — 9 requirements / 27 scenarios and 7 / 15, as expected
- [x] 5.3 Commit the archive; do not push
