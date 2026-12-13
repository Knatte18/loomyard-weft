---
round: 1
ledger:
  - key: quarry-runner-non-git-error-lost
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: checkfloor-doc-stale-exported-reason
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised two findings, both open.

`quarry-runner-non-git-error-lost` (F1): quarry's git now goes through `gitexec.Run`, which can fail for reasons other than git rejecting the command (freeze refusal, floor error, exec error).
quarry does not keep that error, so `internal/planglyph`'s `Delta` and `EncloseAt` either report a quarry outage or, for a per-file blob read, succeed with changes missing.
The proposed fix changes the runner seam and the error contract of `Delta` and `EncloseAt`, so it needs a fresh review.

`checkfloor-doc-stale-exported-reason` (F2): the doc comment of `CheckFloor` in `internal/gitexec/gitexec.go` still gives the old reason for exporting it.
