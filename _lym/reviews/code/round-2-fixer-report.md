---
dispositions:
  - id: F1
    disposition: deferred
    reason: "The two choices are a test-kit seam across internal/dobbyengine, internal/beamcli and hubforge, or the parent's acceptance of the four stand-ins. The parent must record which. Building it needs hubforge to seed landed archive runs that reportengine.ComputeTiming counts, and reportcli.ComputeTiming's journalctl spawn kept out of tier0; neither is established, and the daemon harness move rewrites three test functions across two packages."
  - id: F2
    disposition: deferred
    reason: "verifytree's only marker writer, writeMarker in internal/verifytree/marker.go, is unexported, and no battencli test reaches it. Route (a) needs a tier1 battencli test to spawn the verify command, and whether that is allowed under PATTERN-test-speed is unverified. Route (b) needs the parent's acceptance of the raw marker. The parent must record which; no export of writeMarker is made, since it would widen verifytree's public surface for test use."
  - id: F3
    disposition: deferred
    reason: "The coverage of timingMedians rests on F1's route, a hub with landed runs seeded through hubforge and a hermetic machine-sleep read. It closes when the parent chooses F1's route (a) or accepts the gap with F1."
---

# Round 2 fixer-report

Nothing fixed.
All three findings leave the choice to the parent: each offers either a new test seam or the acceptance of a stand-in.
No file in the working tree was changed, so there was nothing to commit, red-check or self-check by forks.

## Changes

None.

## Disputed

None.
The premises hold: the four fakes in `newStallHarness` and the raw marker in `TestVerifyRunning` are still there, and `timingMedians` has no test.

## Deferred

- F1: the parent chooses between building the daemon test kit and the beamcli route, or accepting the four stand-ins in the run's record.
- F2: the parent chooses between moving the marker rows into a `verifytree` test with a tier1 driven row, or accepting the raw marker in the run's record.
  Read: `internal/verifytree/marker.go` (`writeMarker` unexported, `ReadMarker` exported), `internal/battencli/dobbynotice.go:276` (`VerifyRunning` reads through `ReadMarker`).
- F3: closes with F1's choice.

## Rulings

None reached this round.
