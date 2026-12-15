## MODIFIED Requirements

### Requirement: Command descriptions stay within the length guideline

Every slash-command `description` SHALL be a verb-first phrase of roughly 60 characters or
fewer, with longer explanation moved into the command body, while remaining specific enough to
convey the command's purpose. It SHALL NOT restate mechanism or capability detail already
covered by the command body or the plugin's README — the description's only job is to let the
model and the user distinguish this command from others at a glance.

#### Scenario: Trimmed descriptions

- **WHEN** the `statusline-install` or `statusline-uninstall` command is loaded
- **THEN** its `description` is ≤ ~60 characters, verb-first, and still conveys purpose

#### Scenario: Alias command description defers to its skill

- **WHEN** a command's entire body delegates to a skill
- **THEN** its description states the command's purpose in one clause and does not duplicate
  the skill's own trigger phrases or mechanism narrative

### Requirement: Plugin skills declare version and third-person descriptions

Every plugin `SKILL.md` SHALL declare a version in its frontmatter matching the plugin's
`plugin.json` version — as a top-level `version` key, or as `metadata.version` where the skill
keeps its frontmatter within the Agent Skills field set — and SHALL phrase its `description` in
the third person ("This skill should be used when…"). The description SHALL consist of the
trigger phrases and activation scenarios a model needs to decide whether to auto-activate the
skill, and SHALL NOT restate the skill's mechanism, implementation detail, or capability
narrative — that content belongs in the plugin's README, which is read on demand rather than
loaded into every session. When a description is edited to remove length or prose, every
trigger phrase or activation scenario it previously covered SHALL remain present (verbatim or
in equivalent phrasing), and the edit SHALL be verified by exercising the skill's natural
trigger phrases in a live session and confirming auto-activation still fires — not assumed from
re-reading the trimmed text.

#### Scenario: Skill frontmatter carries version

- **WHEN** a plugin's `SKILL.md`, such as the `session-finalise` one, is loaded
- **THEN** its frontmatter declares a version equal to the plugin's `plugin.json` version —
  `metadata.version` for `session-finalise`

#### Scenario: Third-person skill description

- **WHEN** a plugin's skill description, such as the `session-finalise` one, is read
- **THEN** it is phrased in the third person and still lists its trigger phrases/scenarios

#### Scenario: Description carries trigger surface, not capability prose

- **WHEN** a plugin's `SKILL.md` description, such as the `session-finalise` one, is read
- **THEN** it lists the phrases and scenarios that should activate the skill, and does not
  restate the mechanism or capability narrative the plugin's README already carries

#### Scenario: Trigger coverage preserved across an edit

- **WHEN** a skill's description is shortened to remove capability prose
- **THEN** the set of trigger phrases and activation scenarios it covers is unchanged from
  before the edit

#### Scenario: Activation verified, not assumed

- **WHEN** a skill description has been trimmed
- **THEN** the skill's auto-activation is exercised against its documented trigger phrases in
  a live session and confirmed to still fire, rather than inferred solely from re-reading the
  new text

### Requirement: Marketplace entry descriptions stay within the length guideline and defer capability detail to the README

Every `marketplace.json` plugin entry `description` SHALL stay within roughly 50–200
characters, explain the plugin's purpose in active voice, and SHALL NOT restate implementation
or mechanism detail that duplicates the plugin's README. The entry is loaded as part of the
always-on plugin catalog; the README is read on demand.

#### Scenario: Entry within the length guideline

- **WHEN** a plugin's marketplace entry, such as the `session-finalise` one, is read
- **THEN** its `description` is within roughly 50–200 characters

#### Scenario: Entry states purpose, not mechanism

- **WHEN** a marketplace entry description is read
- **THEN** it conveys what the plugin does in one or two clauses and does not restate the
  step-by-step mechanism the plugin's README documents

#### Scenario: Consistent trim across surfaces

- **WHEN** a plugin's `SKILL.md` description, command description, and marketplace entry are
  compared
- **THEN** none of the three duplicates capability or mechanism prose that lives in the
  README, and each is sized to its own guideline (skill: trigger phrases and scenarios;
  command: ~60 characters; marketplace entry: ~50–200 characters)

## REMOVED Requirements

### Requirement: Skill bodies stay within the size guideline

**Reason**: Its only scenario checks the discontinued `project-scope` skill, so the title no longer describes a true check. A replacement requirement covers the remaining plugin skill.
**Migration**: See "Plugin skill bodies stay within the size guideline".

## ADDED Requirements

### Requirement: Plugin skill bodies stay within the size guideline

A plugin `SKILL.md` body SHALL stay under the ~3,000-word guideline, with detailed reference
material, quick-reference tables, and extensive examples moved into `references/` and
pointed to from `SKILL.md`; every referenced file SHALL exist.

#### Scenario: session-finalise skill body within the guideline

- **WHEN** the `session-finalise` `SKILL.md` is loaded
- **THEN** its body is under ~3,000 words and references the externalized `references/`
  files, all of which exist on disk
