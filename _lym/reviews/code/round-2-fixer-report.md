---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

## Changes

All three findings share the change description, so they are one commit (`a51bc49cb`).
The self-check's changes are a second commit.

- **F1:** `TargetRefused` reads `PairRefusalStands` for every pair, and `parentPushState` reads a pair parent through `RefusedPushStands`.
  The beam carve-out is gone from `PATTERN-pair-remote`, the `runpusher` package doc and the change description.
  `Start`'s doc comment held no beam qualifier, so it is unchanged.
  The fact the fix left unverified: the tests of the landing's parent read (`landlocally_integration_test.go`) use the prime parent alone, so none pins a beam parent.
  The new pair branch of `parentPushState` has no test of its own.
- **F2:** `guard` stops a non-pusher push without pausing when the verdict names sides to rescue.
  Its doc comments, the `loomcli` package doc, `PATTERN-owner-machine` and the change description say so.
  The unverified rows were `StoppedLeavesOutAParentBranchOriginDidNotMove`, `StoppedOwnBranch`, `StoppedNamesOnlyTheStoppingOwnBranch` and `EndedElsewhere`.
- **F3:** `exemptPusherFromPauseGate`'s doc comment and the design decisions name the hibernate trade-off.
- **From the self-check:** an attempt that ends in a rescue now settles the parent target's landings through `SettleRefused`, pushing nothing.
  `PATTERN-owner-machine`'s sentence names which stops still pause, and the `runpusher` doc's refused-parent sentence is narrowed.
  The conditions rows lost their `WithoutABeam` suffix.

Red checks, each run before the code change:

- `TestPrePushCheckGuard` (tier 0): the four rows above failed on a `pause` call and a `paused before its push` notice.
- `TestNewDeps_ConditionsStopOnAHandOverMarkOrARefusedPush/ANotFastForwardRefusalHoldsNoBeamPair` (tier 1): failed on the refused-push reason.
- `TestRun/AGuardRescueStillSettlesALandingOriginHolds` (tier 0): failed with no run marked done.

Tier 0 and tier 1 of `runpusher`, `loomcli` and `beamcli` as last run pass; `beamcli` has no tier 0 run in this round.
One earlier tier 1 run of `beamcli` failed outside any test:
`TestDobby_ReexecsOntoAReplacedBinary` left a `lym loom pusher` process running.
The two later runs passed. I did not find its cause.

## Self-check

- fix-consistency, MEDIUM, `PATTERN-owner-machine` "either stop" is ambiguous: fixed.
- fix-consistency, LOW, `WithoutABeam` row names state the removed carve-out: fixed.
- fix-proposal, MEDIUM, a diverged beam's landings were settled by neither the dobby nor its pusher: fixed differently,
  in the pusher's attempt, since the reviewer's ruled start condition stays.
- fix-proposal, LOW, the `runpusher` doc's refused-parent sentence is false for a beam: fixed.
- fix-code-correctness: no findings.
- fix-affected-set: no findings.

The `settleBesideRescue` change was made after the forks ran, so no lens checked it.

## Disputed

None.

## Deferred

None.

## Rulings

None.
