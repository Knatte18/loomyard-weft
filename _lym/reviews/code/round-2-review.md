---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "LoopSpec.LeavesToDriver now skips the loop's re-step only for the driver-bounded classes of a Go-seeded loom run (looparm.go reads the seed) and of batten (arm.go). A prompt-driven run keeps the re-step its stencil relies on. The loop's only callers are the loom and batten arms, and the one agent-facing --until-stop text is the prompt-driven driver's stencil, so no caller loses a retry the record grants. Each bounded class now gets the driver's one fresh start, and the table counts it."
  - id: F2
    status: resolved
    answer: "lymClassOf reads the Stuck cause only for an OK blocked stop that is neither a landing halt nor a precondition halt. An error stop at a blocked run reads its transient class. The new TestDecideDrive rows pin the git-transport wait at a gate-attempts halt within and past the bound, and the agent-start fresh start at a blocked run."
  - id: F3
    status: resolved
    answer: "ClaimTransportFailureAtPush, Refusal_ClaimRejectedOverAMovedRef and DeferredPush_ClaimPushStillAheadIsRefused pin both wraps. The non-claim deferral row asserts the claim sentinel is absent."
  - id: F4
    status: resolved
    answer: "TestFixerSpawnFailureIsAForkError drives both spawn sites with a failing starter. It asserts ErrFixerFork, the start's own error, the message prefix and the fixer-fork class."
  - id: F5
    status: resolved
  - id: F6
    status: resolved
    answer: "pushOwnerCommit wraps ErrClaimPushRefused only for a claim whose push failed with PushFailureNotFastForward, or whose push stayed deferred after the second attempt. The HasUnpushed read error and other push classes stay unwrapped."
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
    answer: "settleStop replaces the last rule in d.rules with the board-sync hand-back rule, and the new test asserts that the report quotes the hand-back rule and not the re-step rule."
---

No new finding reaches BLOCKING on a hunk the round-1 fixes changed, and every prior finding is resolved.

## Focus verdicts

**Loop re-step against the bounded rows.**
For a Go-driven run each bounded class gets exactly one start from the driver after the failing one, and the second failure is handed back.
`agent-start`, `strand-lost` and `fixer-fork` get two producer calls before the hand-back.
`board-claim` gets two claim writes with one board sync between them.
The loop skips its re-step through `LeavesToDriver`, armed in `internal/loomcli/looparm.go` (Go seed only) and `internal/battencli/arm.go`.
The prompt-driven driver keeps the loop's one re-step, since `shed-template-driver.md` relies on it.
No other site arms a `LoopSpec`.
The burler producers' own in-call second start (`burlerfix.go:343`, `burlerreview.go:493`) predates this diff and is not a retry the record governs.
Not a defect.

**`lymClassOf` and `Stop.Key`.**
`haltCause` reads the entry at `HistoryLength-1` only when the key's state is blocked and that entry is a Stuck of the stop's own producer.
`lymClassOf` uses that cause only for an OK blocked stop that is neither a landing halt nor a precondition halt.
In shedengine only the precondition halt (`restoreUnderRunLock`) blocks without appending an entry, and it is excluded by its prefix.
The budget halt, reroute-cap halt and halting Stuck each append the entry they halt on.
An error stop at a blocked run (bootstrap, busy, interrupted) reads only its transient class.
The cause is read only for a stop its entry describes.
Not a defect.

**Lost strand inside a seat run.**
A chair whose start fails with `ErrStrandGone` reaches the producer typed: `Run` returns the error and `errorExit` wraps it with `%w`.
A writer seat's start error is flattened into `SeatResult.StartError` and re-raised wrapping `ErrNotStarted`.
It therefore classes `agent-start`, which still lands in the same `agent-failure` row.
`Wait` never returns `ErrStrandGone`.
At a gate re-prompt the run relaunches or ends the gate, and a strand lost during the wait raises the unexported `errStrandNotTracked` or `errStrandPaneBindingCleared`.
Neither wraps `ErrStrandGone`, so no transient class reaches the driver and the stop goes to the tackler.
This sits outside the files this round changed and below BLOCKING; see Rejected.

**Board claim retry.**
A claim committed locally whose push was refused is pushed by `boardengine.Sync` when origin's move replays cleanly.
The re-stepped `claimBoardEntry` then rewrites an unchanged status.
`StageAndCommit` commits nothing, `pushOwnerCommit` finds the board level with origin and returns nil, and Worktree-Create goes on.
A replay that conflicts makes the sync fail, and the driver hands back with no re-step, as `TestGoDriver_FailedBoardSyncHandsBackWithNoRestep` pins.
A claim that was committed and pushed raises no refusal.
A push still deferred under a held lock refuses again at the second stop, which is handed back within the bound.
Not a defect.

## Rejected

- `internal/shedadapters/multillm.go:194,295` and `burlerfix.go:403` mark every failed gate `gate-attempts`, including a terminal gate result (`GateOutcome.Reason` set) whose attempts were not spent.
  `TestMultiLLMProducer_MapsTheLeadResult`'s "done with a failing gate" row pins that case.
  So the gate-attempts row spends one fresh session on a terminal verdict, and `StuckGateAttempts`' doc and the change description's "a gate that ran out of attempts" overstate what the cause names.
  At most one extra session, and none of these files is in this round's changes, so it is not raised here (MEDIUM in a full round).
- A strand lost from reed during a seat or shuttle run's wait (`errStrandNotTracked`, `errStrandPaneBindingCleared` in `internal/shuttleengine/wait.go`) never classes `strand-lost`.
  The chair's error goes up typed but unclassified, and the writer's is formatted with `%v` and wrapped as `ErrAgentDied`.
  The record names `strandGoneError` as the raise site, the files are not in this round's changes, and the result is the tackler's pre-existing handling, so it is not raised here.
