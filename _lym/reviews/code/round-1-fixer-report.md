---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "No entry was added to auditedNegativeVerdictReturns for this finding: the new return passes on an error value and the scan counts no new site, so an entry would fail the test."
  - id: F4
    disposition: fixed-differently
    reason: "Building the input from shedrun.LoopEnvelope cannot work: writeLoopEnvelopeFile wraps the envelope as {loop_id, envelope}, so stopEnvelope would read no kind, and retireEnvelope renames the file at delivery. The loom-arbiter request now carries the stop envelope and report paths, and the broker refuses a path outside the target worktree."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "The circling arbiter stop still returns the sentinel: settlerRefusal admits any caller that is not the arbiter, so a caller whose listing scope does not reach the target could leave a live arbiter unreported. The weaver reclaim, which the finding did not name, tolerates it too."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed-differently
    reason: "The result records no Error as proposed, and also the start error's text and a setup-screen mark. Without them a tented start lost its cause and matched no ErrSetupScreen, so gatefixer would mark a setup screen transient."
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed-differently
    reason: "CallWatching hands no pending response to the progress callback. The daemon's pending response already names the receiver, so the client keeps it in its wait state rather than the daemon's wait-reply answer gaining it."
  - id: F18
    disposition: fixed
  - id: F19
    disposition: fixed-differently
    reason: "A timer on the client's clock fires under the fake clock's AutoAdvance in BrokerCallRetriesAbsentOrOldDaemonUnderItsCapAndFailsAtOnceOnAnythingElse and adds to the waits it asserts. The exchange is bounded by the connection's own deadline of retryCap instead."
  - id: F20
    disposition: fixed
  - id: F21
    disposition: fixed
  - id: F22
    disposition: fixed
  - id: F23
    disposition: fixed
---

## Changes

- F1: `shed step` inside a tent runs the recipe's `TentedStep` (a new table field), and the tented step accepts the worktree's own run id.
- F2: the broker admits an empty prompt for an unawaited spec, and the host runner opens such a session.
- F3: a brokered start that recorded a failure and no strand returns an error.
- F4: the tented arbiter sends its two files through `Runner.RunArbiter`; `Deps.Brokered` now takes the call's `Input`.
- F5, F6: a brokered step stop ends the listed strand through the broker; `ErrStrandNotListed` marks a gone one and the webster, gatefixer and weaver reclaims tolerate it.
- F7, F19, F21: message, exchange deadline, `PATTERN-strand-broker.md`.
- F9–F15, F18: the host runner's ungated start, the step's exit code, the handle's run directory, resume's `--why`, the join's list error and the four result fields.
  A brokered `Open` now answers no run directory, so the test asserting `/rd` was corrected.
- F14, the fact the `fix` left unverified: the agent policy grants a tent read and write on the Bolt, and `loom goto` already records a settle through the same call.
  No tented run was driven to see that event committed.
- F20, the fact the `fix` left unverified: a start with no parent records an empty reed parent (`addStrandLocked` copies `spec.Parent`).
- `run.go` shrank by one line net and its file-length ratchet entry was lowered to match.

## Checks

The unit gate passes over the changed packages and `cmd/lym`, and comment lint passes.

`TestSmokeTentedCallerReachesReedOnlyThroughTheBroker` passes on the local host, in both its run and re-run.
The farm host skips it because tenter's approval store is read-only there.
The gate call exits 1 on a budget finding: the package takes over 300s against the 60s default.

Red-checked, each failing with its covered code broken:

- `TestDecide`: the unawaited start with no prompt, the arbiter's refused stop files and its join by stop envelope.
- `TestRunner_Brokered`: the unlisted-stop sentinel, the open with no run directory, the start that recorded no strand, its setup-screen error and the step stop's End request.
- The broker client test's `StartArbiter` row and the arbiter call test's input assertion.
- The smoke test's worker parent, sibling rebinding and step result (F8, F20).

No test was added for F1, F9 to F12, F14 to F17, F19, or the weaver reclaim.
The smoke test's step fails before any envelope is printed, so it does not cover F9's exit code.

## Self-check

- fix-code-consistency, MEDIUM, weaver reclaim left out of F6: fixed.
- fix-code-consistency, MEDIUM, F10 loses the setup screen: fixed.
- fix-code-consistency, LOW, an arbiter join ignores the stop: fixed.
- fix-code-consistency, LOW, stale `retryCap` comments: fixed.
- fix-proposal, MEDIUM, F10 drops the start's cause: fixed (same as the consistency finding).
- fix-code-correctness, MEDIUM, F10 drops the start's cause: fixed (same).
- fix-code-correctness, LOW, the `StopStepRuns` doc is stale for a brokered runner: fixed.
- fix-code-correctness, LOW, a failed strand record loses an unawaited session: fixed; such a run now records a failure naming the strand.

## Disputed

## Deferred with reason

## Rulings
