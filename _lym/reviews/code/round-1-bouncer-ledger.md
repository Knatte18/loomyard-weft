---
round: 1
ledger:
    - key: goto-resume-wording-duplicated-literal
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: summary-claims-publish-halt-row
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: summary-blast-radius-too-narrow
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 raised three findings, all `consistency`.

- The goto-and-resume wording is held both in `gotoResumeStep` (`internal/landingshed/verifygate.go`) and in `gotoResumeWayForward` (`internal/landingshed/finalize_dirtyparent.go`), against the one-named-constant rule.
- The change description in `_lym/landing/summary.md` says a Publish row halts with `--to Publish`, which no production caller does.
- Its `## Merge danger` blast radius names `landingshed` only, while the diff also touches `burlerengine` and `verifytree`.
