---
round: 1
ledger:
  - key: rename-scribe-skills-empty-list-invalid-yaml
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: test-economy-costly-case-definition-opened
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: code-review-rubric-names-comment-skill
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-own-skill-list-warning-one-role
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: notice-claims-build-skills-gone
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round. The review finds that the change does what the board entry asks, with one correctness defect in the `language.yaml` rewrite (`internal/languageconfig/reinterpret.go`): emptying a block list whose key line has a comment yields unparsable YAML, and the reinterpretation marker prevents a later repair. This is the only gating key.

The other four keys are wording gaps: the test-economy fragment's critical-case definition, a retired skill kind named in the code-review rubric, the change description's warning about hub-set skill lists, and the mailed notice's claim about scribe's build skills. Commit 9fa77c0f2's message repeats that last claim and stays as pushed.

The review rejected two lens findings (the test rule split against `PATTERN-one-job-text`, and a lost comment on a dropped list entry); they have no ledger key.
