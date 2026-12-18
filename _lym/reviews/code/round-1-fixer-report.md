---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## Changes

- **F1:** `_lym/landing/summary.md` now says "the anchored-push rows of `TestPushPairAnchored_LandsBothSidesAndClassifiesEachRejection`", with no count.
  The file is a run record, so this round made no commit of it.
  `lym loom validate-description` passed after the edit.
- **F2:** the header of `internal/fabricengine/broadrig_test.go` now says the rig copies each test's hub from a hub template and adds the pairs a template lacks.
  Committed as `0840ad347`.

No test or assertion changed, so there was nothing to red-check.

`lym gate test --guards ./internal/fabricengine` passed.
`lym loom lint-comments --base b8263aaa3` reported no finding.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

## Deferred

## Rulings
