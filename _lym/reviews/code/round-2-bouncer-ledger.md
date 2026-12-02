---
round: 2
ledger:
  - key: dobbyengine-tests-fake-foreign-seams
    rounds: [1, 2]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: battencli-tests-handwrite-foreign-records
    rounds: [1, 2]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: kept-stall-chased-with-empty-detail
    rounds: [1]
    status: resolved
  - key: failed-read-drops-stall-double-chase
    rounds: [1]
    status: resolved
  - key: no-test-awake-time-gate-verify-overrun
    rounds: [1]
    status: resolved
  - key: overrun-never-posted-only-under-autonomy-on
    rounds: [1]
    status: resolved
  - key: no-test-row-sight-survives-pause-restart
    rounds: [1]
    status: resolved
  - key: no-test-gate-underworktree-filter
    rounds: [1]
    status: resolved
  - key: no-test-child-recipe-and-medians-conversion
    rounds: [1, 2]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: timing-medians-seam-no-context
    rounds: [1]
    status: resolved
  - key: no-row-session-zero-and-absent-worktree
    rounds: [1]
    status: resolved
---

Round 1 raised eleven findings, all `design`.
Round 2 re-reviewed them and raised three, carrying round 1's F1, F2 and F9.

Still open:
- The dobbyengine stall harness fills four seams other modules fill (`DeclaredWait`, `VerifyMarker`, `TimingMedians`, `RowPhase`) with hand-written fakes.
  Its fix needs a test kit exported under `internal/testkit` and rows moved into `internal/beamcli`, or the parent's acceptance of the gap.
- `TestVerifyRunning` in battencli writes verifytree's marker as raw YAML.
  Verifytree's only writer is unexported, so the fix moves the marker rows into a verifytree test or the parent accepts the gap.
- `timingMedians`' conversion of the timing report and its cancelled-context failure are untested.
  The recipe half is pinned; the rest waits on the route F1 needs.

Resolved: the failed-read chase paths, the awake-time pins, the sight, worktree and session-zero rows, the autonomy gate on the overrun post, and the timing seam's context.
