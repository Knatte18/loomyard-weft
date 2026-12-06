---
dispositions:
  - id: F2
    disposition: fixed
---

F1 is a `decision`-class finding held by the parent; it is neither fixed nor reported here.

## Changes

- F2, fixed as proposed (`internal/slackengine/start.go`, `export_test.go`, `relay_test.go`):
  - `ensureThroughArea` reads the supervisor's status first and returns for a hub that is not configured, and, with `whileAway`, for a presence other than slack.
    It then starts the creel daemon while a button is on, and then returns `OutcomeLive` for a live relay, so a live relay whose daemon died still gets it back.
  - The doc comment of `ensureThroughArea` states the exceptions.
    The comments of `EnsureRelay` and `EnsureRelayWhileAway`, and `internal/slackengine/doc.go` and `internal/slackcli/doc.go`, say the same.
  - `StarterWithArea` takes the status seam.
  - The inside-an-area table in `TestEnsureRelay` gains `whileAway` and `status` fields and three rows:
    `TerminalPresenceWhileAwayStartsNeither`, `UnconfiguredHubStartsNeither` and `LiveRelayStillGetsItsDaemon`.
- Red-check: with the terminal-presence case disabled in `start.go`, `TestEnsureRelay/InsideAnAreaStartsTheCreelDaemonThenAsksTheSupervisorToStartAndSpawnsNothing/TerminalPresenceWhileAwayStartsNeither` failed
  (`Ensure(inside an area) = "started"`, steps `[creel start]`; want `"terminal"`, no steps).
  The break was restored; the working tree holds only the intended change.
- Commits: `e169bce02` (code and test), `23a89d452` (comment reflow), and a final commit for the twin docs.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW: the twin comments in `EnsureRelay`, `EnsureRelayWhileAway`, `slackengine/doc.go` and `slackcli/doc.go` did not state the new exceptions. Fixed as proposed.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
