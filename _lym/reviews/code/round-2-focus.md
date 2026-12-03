---
round: 2
focus:
  - "In `internal/gatecli/run.go`, at both `runLints` call sites, check what `lym gate test --gate <key>` does for a key whose `lints` omit `comments`, such as `darn-write` in `_bolt/_lym/config/gate.yaml`: does it say it did not lint comments and name `lym loom lint-comments`, and is the base computed only when needed?"
  - "In `internal/gatecli/failurereport.go`, `commentLintBase` picks the base the comments lint reads from: does it match the base the darn gate uses (`taskMergeBase` in `internal/loomcli/subjects.go`, from the merge record's `MergedTip`) when the local parent branch lags a merged tip, and does the import it needs avoid a cycle?"
  - "Check that every doc, template comment and landing-summary claim about which commit the `comments` lint reads from (`internal/gatecli/doc.go`, `internal/gateslot/template.yaml`, `_lym/landing/summary.md`, including its Merge danger door) matches what the diff's code does."
  - "Check that the fixer stencils (`contracts/stencils/gatefix/gatefix-body-darn.md`, `contracts/stencils/webster/webster-body-verify-fix.md`) state nothing a fixer of either kind was not given, such as a time budget, and that no line tells a fixer to stop before it fixes the failures it was listed."
---

The focus lists where to look; it caps nothing.
