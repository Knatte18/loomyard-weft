---
round: 2
ledger:
  - key: second-exported-parent-resolver
    rounds: [1]
    status: resolved
  - key: tickstarts-forget-board-answers-untested
    rounds: [1]
    status: resolved
  - key: first-pass-driver-live-refusal-mails-orch
    rounds: [1]
    status: resolved
  - key: overview-run-watch-driver-hold
    rounds: [1]
    status: resolved
---

Round 1 opened four keys.
The dobby's parent reads went through a newly exported `hubgeom.ParentOfRecorded` instead of `hubgeom.ParentOf` alone, against `PATTERN-owner-machine`.
The per-tick `ForgetBoardAnswers` call in `TickStarts` had no test pinning it.
`firstPassExited` counted exit 82 from a live batten driver as a refused start and mailed the orch.
`docs/overview.md` did not name the batten driver-lock hold on a run-watch stop.

Round 2 resolved all four and raised nothing new.
`DobbyParents.Of` now reads only `hubgeom.ParentOf`, keeping its answer for good only when the origin record stands on reads before and after.
The tier-1 dobby-deps test pins `ForgetBoardAnswers` per tick.
Exit 82 backs off without a refusal or a notice.
The overview's run-watch paragraph matches `driverSettles`.
The review noted two items it did not raise:
`lym beam status` renders a driver-live backoff as a refused start with empty text, a LOW display defect;
and a start record stays in the dobby's state after the task becomes a run, which changes no behaviour.
