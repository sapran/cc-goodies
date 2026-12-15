## MODIFIED Requirements

### Requirement: Every plugin assessed against every applicable rubric item

The audit SHALL assess every plugin registered in the marketplace when it runs, plus the
top-level `marketplace.json`. Each applicable (plugin, rubric item) pair SHALL receive a
verdict of `pass`, `gap`, or `not-applicable`. Every `gap` SHALL carry file:line evidence and
a severity; every `not-applicable` SHALL carry a reason.

#### Scenario: Complete coverage matrix

- **WHEN** the audit completes
- **THEN** every plugin has a recorded verdict for every rubric item that applies to it

#### Scenario: Gaps are evidenced and severity-rated

- **WHEN** a verdict is `gap`
- **THEN** it includes file:line evidence and a severity rating

#### Scenario: Not-applicable verdicts are justified

- **WHEN** a rubric item is marked `not-applicable` for a plugin
- **THEN** a reason is recorded explaining why the item does not apply
