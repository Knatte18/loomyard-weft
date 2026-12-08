---
round: 1
ledger:
  - key: second-exported-parent-resolver
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: design-wrong
  - key: tickstarts-forget-board-answers-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: first-pass-driver-live-refusal-mails-orch
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: overview-run-watch-driver-hold
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 opened four keys.
The dobby's parent reads went through a newly exported `hubgeom.ParentOfRecorded` instead of `hubgeom.ParentOf` alone, against `PATTERN-owner-machine`; its fix changes an exported interface.
The per-tick `ForgetBoardAnswers` call in `TickStarts` had no test pinning it.
`firstPassExited` counted exit 82 from a live batten driver as a refused start and mailed the orch.
`docs/overview.md` did not name the batten driver-lock hold on a run-watch stop.
