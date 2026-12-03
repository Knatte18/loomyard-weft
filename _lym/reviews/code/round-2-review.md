---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "UpsertTaskWithRecord and StoreDecisionRecord run the write section on a copy whose recordReplaced is set when the record bytes change. boardWriteDraft appends the replacement part beside any field change. recordupsert_test.go asserts the record-only event and no event for identical bytes."
  - id: F2
    status: resolved
    answer: "TestBoltReplayByEntry's row EventRecordAppendsOfBothMachinesMergeByLine pushes a git-on append over an origin append of the same file through newReplayedHub, which calls boardkit.InstallReplay. A missing registration would send the commit to the cherry-pick fallback against origin's add of the same file and fail the tip and merged-lines assertions."
  - id: F3
    status: resolved
    answer: "TestPush_BoardReplay's new row drives boardengine.Sync over a field both sides changed and asserts exactly one replay-lost line naming T1 a, pushed to origin. The failed-push path still has no row; that is a missing test of a single branch, which the rubric does not flag."
  - id: F4
    status: resolved
  - id: F5
    status: resolved
    answer: "Every RegisterBoltReplayer(FabricReplay{}) in the module now sits beside RegisterBoltReplayer(hubevents.Replayer{}), and boardkit.InstallReplay registers both."
  - id: F6
    status: resolved
    answer: "ReplayVerdict stamps each finding with its replayer's name; AppendReplayLosses files a loss under an entry only for the board replayer, and replayLossText names the replayer. events_test.go pins a heddle refusal on a board slug left without an entry."
  - id: F7
    status: resolved
  - id: F8
    status: resolved
---

I read the round's fixes against the decision record and the focus directive.
I ran `lym gate test --tier 1` over `internal/hubevents`, `internal/boardengine`, `cmd/lym`, `internal/fabriccore`, `internal/fabriclayout`, `internal/fabricengine`, `internal/boardcli` and `internal/reportconfig`.
Every test passed except `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain`, which the Rejected section covers.

Focus answers:

- A record-only `--record-file` upsert records `replaced the decision record of S1 idea`, and an identical record records nothing (`recordupsert.go`, `events.go#boardWriteDraft`).
- `hubevents.Replayer` is driven through a real Bolt push of two machines' appends, under `boardkit.InstallReplay`.
- A replay loss names its replayer, and only the board replayer's losses are filed under an entry.
- Each draft of one append is stamped a nanosecond after the one before it, so `sortLines`, `ReadSpan` and `Replayer.Apply` keep the batch order; the hubevents test pins six drafts under a constant clock.
- `TestPush_BoardReplay` covers one loss recorded once through `boardengine.Sync`; no row covers a failed push, which the rubric does not flag as a single-branch gap.
- Every process and test binary that registers the board's replayer registers `hubevents.Replayer` too, and the pre-run guard requires it.
- The blast radius `hub` covers a replayer in every Bolt replay and the `Bolt.Push` change for the config reconcile.

## Rejected

- `internal/hubevents/event.go#ReadSpan` is reached by no main package, so the `PATTERN-test-only-code` guard `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` (`cmd/lym/testonlycode_linux_test.go:98`, tier1, `//lym:only upkeep`) fails on this tree.
  The decision record's Exports line asks for the span reader for two later parts, and the guard's allowlist admits a temporary entry only for the farm parts.
  No line this round changed causes it, since `ReadSpan` predates the round's fixes, so the incremental round's rules leave no site to raise it at.
  The parent's choice stands open: admit `internal/hubevents.ReadSpan` to `testOnlyCodeAllowed` and widen that list's temporary kind beyond the farm parts, or move the reader into a test-support package until a later part adds its production caller.
