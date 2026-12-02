---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

# Fixer-report, code review round 1

## Changes

- **F1** (commit 5f89bdfaf): `gateHoldRefusal` in `internal/shuttleengine/gatehold.go` returns the gate-hold `*SessionBusyError`.
  `Runner.Send` keeps its early check through it, and `sendVerified` runs it after the idle wait, before the pause check and any paste.
  No gate closure sends to its own writer through the verified path (grep of the closures that build `GateSpec`), so the moved check refuses no send of the run's own.
  New test `TestGate_HoldRefusesSendPastTheIdleWait` drives `Run.Send`, which has no early check.
  Red-checked: with the `sendVerified` check removed, the test failed (the send was typed twice, `ErrSessionBusy` was not returned).
- **F4** (same commit): new `TestGateHolds_ReadsOnlyALiveHolder` covers a live pid, a dead pid (`math.MaxInt32`), an unparsable file and an absent file through `gateHolds`.
  It does not touch the `isAlive` seam, so it stays parallel.
  The reviewer's proposed form (SessionIdle and Send inside the gate closure) cannot hold: `beginGateHold` overwrites the file with the live pid first.
  This is a fix of the same premise through `gateHolds` directly, which the review named as its fallback.
  Red-check: not run for this test; it adds a case to code that already behaves so, and no code under test changed.
- **F2** (commit 1744d39f3): `circlingWayArbiterHolds` now says the deadline alone frees the stop.
  `orch-role.md` and `role-autonomy.md` carry the wording the review gave.
- **F3** (same commit): `arbiterHold` returns the marker and whether it was found; `settlerRefusal` decides `held` against `circlingDeps.now`.
  `preRun` sets `now` to `time.Now`.
  `circlingFake` gains `arbiterMarker` and `arbiterPastDeadline` in place of `arbiterHeld`.
  New rows: `TestCirclingVerb_Records` another caller past the deadline; `TestCirclingVerb_Refusals` the arbiter past the deadline.
  Red-checked: with `held := found`, both rows failed (exit 1 where 0 wanted, exit 0 where 1 wanted); restored, and `git diff` showed only the intended changes.
- **F5** (same commit, then commit 105424bfb): `circlingDeps.arbiterCallerErr` is set by `preRun` when the geometry does not read, and `settlerRefusal` refuses on it first.
  A new `TestCirclingVerb_Refusals` row covers it.
  Commit 105424bfb reads the geometry once: `isArbiterStrandOfRun` in `internal/loomcli/decision.go` takes the geometry, and both `runArbiterStrand` and `preRun` use it.
- **F6**: `_lym/landing/summary.md` names `**Blast radius:** runs`.
  Also updated from the self-check: the refusal wording, the post-idle-wait hold check, the conditioned send and the added tests.
  `lym loom validate-description` passes.
  The file is under `_lym`, so it is not committed.

## Gate repair

The gate refused two comment lines this round added: a wrapped test comment in `internal/shuttleengine/gate_test.go` and an over-long line in the `sendVerified` doc comment in `internal/shuttleengine/run.go`.
Both are rewritten as one sentence per line, with no change to what they say, and committed on their own.

## Self-check

- fix-consistency, LOW: the description's refusal wording was stale: fixed (summary.md).
- fix-consistency, LOW: the description's Tests section and gate-hold paragraph lacked this round's additions: fixed (summary.md).
- fix-proposal, LOW: an unreadable geometry now refuses a non-arbiter strand with no marker: disputed, every fix worse.
  With no marker, a caller whose arbiter status cannot be read might be the arbiter, which must be refused; admitting it is the original F5 defect.
- fix-proposal, LOW: the moved hold check refuses any verified send in the run directory, and the doc comment lacks the constraint: disputed, premise false for the doc part.
  The `sendVerified` doc comment states that a gate hold fails the send; no closure sends to its own writer.
- fix-affected-set, LOW: `SendConditioned` bypasses `sendVerified`: fixed in 105424bfb with `gateHoldRefusal` before the reading, and the doc comment names the refusal.
  No test added: the check is the one the moved-check test covers through the same helper.
- fix-code-correctness, LOW: the geometry refusal covers every strand caller: same as the fix-proposal finding above, disputed.
- fix-code-correctness, LOW: the second geometry read inside `runArbiterStrand` could fail apart from the first: fixed in 105424bfb by one read shared through `isArbiterStrandOfRun`.

## Disputed

- fix-proposal and fix-code-correctness (geometry refusal for a non-arbiter strand), ground `every fix worse`.
  Evidence: `internal/loomcli/circling.go` `settlerRefusal`; with no marker standing and the geometry unread, `arbiterCaller` is unknown, and treating it as false is the defect F5 names.
- fix-proposal (doc constraint), ground `premise false`.
  Evidence: `internal/shuttleengine/run.go` `sendVerified` doc comment.

## Deferred

None.

## Rulings

None.
