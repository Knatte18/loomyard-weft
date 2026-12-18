```yaml
lens: code-correctness
outcome: reported
```

I traced the code-correctness lens over the diff's changed functions and branches with concrete inputs. I found one LOW finding and no wrong result, swallowed error or inconsistent failure path.

Per function or branch, the case I ran, and the result:

- `shedrecipe.bouncerEntry`, `blocking_escalates`. Absent key: `configBool(cfg, key, false)` returns false, then `!set` sets it true. Key false: stays false. Key null: `configBool` fails with "must be a bool" (`config.go:90-93`). Correct.
- `Bouncer.blockingEscalationDetail` / `escalateRecording`, existing record of an older build with `awaits_operator: true`. Reads its cause, the reason is the accept-only text, and `ReadEscalationFacts` sets `AtHardCap` from `awaits_operator`. Correct.
- `arbiterstop.RuleBudget`:
  - Deferred blocking findings, green gate: accept and continue both open.
  - Red gate over deferred findings: accept closed, continue open.
  - Unreadable input: both closed.
  - Empty facts: accept open, continue closed ("nothing to fix").

  Correct.
- `ExtraRoundOpen` with `GrantRound` 0, no decision, at the hard cap, BLOCKING open: open. With `GrantRound` 3: closed with a reason. Correct.
- `loomcli.grantExtraRound`. Facts error: refuses with retry. Not found: refuses. Granted here with no decision: passes. Closed: refuses with the new way forward. Correct.
- `circlingVerb` accept over BLOCKING, red gate and unread input: records. `finalizeCirclingVerb` with `ErrNoFixReviewHalt` from `acceptFinalize`: refused with the "not after" text (still pinned at `circling_test.go:442`). Correct.
- `stopclass.Settle`:
  - Operator-step, halt 1: operator.
  - Agent failure, halt 3, lymSettles 0: operator.
  - Board claim, halt 2, lymSettles 0: lym.
  - Bounce budget, lymSettles 1 against bound 1: orch.

  Correct.
- `AllowedOverrides`. Cancel at full: operator and orch. A removed row: no row found, so nil. Correct.
- `shedverbs.stepCmd` `fail`. PreStep error marked operator-approval: envelope "refusal" is "operator-approval". `ErrShedBusy`: refusal "". Correct.
- `runLoop`. An error stop the status file does not record: refusal read, passed to `WriteFailedStop`, and blanked in the envelope when unrecorded. Busy stop: "". Correct.
- `shedengine.WriteFailedStop` with Refusal "": clears to "". With operator-approval: writes it. `run.go:411` persists `RefusalOf(callErr)` through `persistMarked`, which overwrites the kind on every write, so a later write never keeps a stale one. Correct.
- `sheddriver.parseDriveStop` and `stopFromStatus`: the refusal key and the status field both reach `Stop.Refusal`. Correct.
- `decideDrive` with a failed producer stop carrying operator-approval and a transient class, `BuildChanged` and `LymSettles` set: no earlier case matches. Done, busy, ownership and empty-kind, paused, deliberate, landing, budget, precondition and awaiting all miss, so it hands back. Correct.
- `classOf` for the same stop with a hand-back decision: operator-step, ahead of `lymClassOf`. Correct.
- `ensureTracked`, restarted driver, open record of class operator-step, status still carrying the refusal: reclassified afresh, again operator-step. Correct.
- `recordHalt`, failed stop: `haltEntryIndex` gives nil for state failed, so the facts go on the stop record. `battencli.recordedHalt` reads them there (`dobbynotice.go:345-352`), so the knock-off sees settle operator. Correct.
- `landingRerunDue` and `withinLymBound` with Settle called without a level. Correct.
- `shuttleengine.checkStart`:
  - Tenter `ErrRefused`, no prime: marked through `refusedStart`.
  - Prime git dir: unmarked.
  - Socket probe `ErrRefused`: unmarked (`tenter.go:238-240`).

  Correct.
- `checkHostGit`:
  - `HostGitRefusal`: matches `ErrHostGitNotApproved`, marked.
  - `HostGitStartRefusal` with no missing layer: wraps `HostGitRefusal` with %w, marked.
  - Missing layer: no match, unmarked.
  - Nil error: returns nil.

  Correct.
- `tenting.hostGitNotApproved`: `errors.Is` against `ErrHostGitNotApproved` is true, and the message is unchanged. Correct.
- `dobbyengine.OperatorStep`:
  - "" gives false.
  - "x; way forward:" gives "", false.
  - Two markers: takes the text after the last one, newlines joined.

  None of the shedadapters or shuttleengine wraps appends its own way forward after a start error. Correct.
- `operatorStepWay`:
  - A class other than operator-step: "".
  - Batten run: names `lym batten run <slug>`.
  - Empty `PairDir`: generic resume text.

  `knockOffHaltLine` then falls back through `cmp.Or`. Correct.
- `knockOffRun` with the hold covering the run: the halt post is made after the pause branch, gated only by the halt key, settle operator and not yet posted, so the post still goes out. The stalls take `holdKnockOffs`. Correct.
- `knockOffs` / `KnockOffDeps.wired()` with Slack nil: does nothing. Correct.
- `warnSlackReach`. No watched run and no listed run, after a warning: ends the episode. Only paused runs listed: keeps it. Correct.
- `chaseStall` / `chaseAgain` with `ErrNoOrchStrand`: counts as sent at every level. Correct.
- `nudgeTakesIdle` / `nudgeFirst` with seams unwired: false, true. Correct.
- `offerPiecer` at level off with the seams wired: starts the piecer with every verb. Correct.
- `fileRecurring` with nil `FileRecurring`: returns nil. Within the interval: skips. Correct.
- `autonomyengine.Hand` / `dispatch`. Triage item with an empty slug: verdict from `ActionDarnFromTriage` at the dobby's reading. Gate hold: orch. Correct.
- `holdOperatorHalt`:
  - Settle orch: not held.
  - Settle operator: held once, with the halt recorded before the hold.
  - Hold error: stays owed.
  - `ErrRunOwnedElsewhere`: refused for good.

  Correct.
- `operatorHoldNote`. `RunState` error: a zero status names no step, so the note names the halt alone. Failed step: the new history entry has empty halt facts, so `status.Halt` is "" and the step is named. Correct.
- `payHold` / `retryHeld`: see F1.
- `batchHeldNotice`: the condition is equivalent to the old one with routing always on. Correct.
- `settleAnswerer` with an answer verdict: relays it. Correct.
- `beamcli.handRunWatchLine`. `ErrNoOrchStrand`: false, nil. A line the module drops as settled: true, nil, as before. Correct.
- `pairRunState` with a status not found: `found` false and the error is passed through. Correct.
- `orchroute.moduleOfRun` with level off: routes to the module. Correct.
- `pawlengine.noticeDrain` at any level: posts. Correct.
- `hubview.haltKind` with an unknown class: unnamed, then Settle. Correct.
- `viewcli.circlingActions` with operator-step awaiting at a Bouncer: no actions now. This only touches a legacy record. Correct.

Findings:

- F1 — LOW, design. `internal/autonomyengine/held.go`, `retryHeld` (diff 014 lines 461-495).
  - Summary: a hold an older build recorded as owed over an escalated held round is now retried unconditionally. It holds a run whose round may have moved on.
  - Cause: the `heldHalt` record lost its `Escalated` field, and the re-read of the round before a retry was removed. Old relay records carrying `"escalated":true,"hold_owed":true` now hold the run on the next tick.
  - Evidence: `held.go` `retryHeld` loops `if halt := record.Held[key]; halt.HoldOwed { ... payHold ... }`; the old code dropped such a halt when `HeldRound` read it as no longer held.

Tool calls:

1. Grepped `internal/shedengine` for the `HistoryEntry` halt field and `internal/shedrecipe/config.go` for `configBool`. My context lacked how the history entry's halt key is shaped and whether `configBool`'s third argument is a default or "required".
2. Grepped the shedadapters, shuttleengine and burlerengine packages for errors wrapped with %w followed by an appended way forward. This checked whether a producer appends its own way forward after a refused start, which `OperatorStep`'s "last marker" rule depends on.

I created no throwaway repositories.
