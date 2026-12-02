```yaml
lens: code-affected-set
outcome: reported
```

Task: lens code-affected-set. For each change in the diff, find what calls, reads or asserts it, and flag anything the diff leaves wrong.

**Set per change**
- `StandInAnchor` now returns `StandIn` instead of a string.
  - Callers: `internal/kwinplace/flow.go:332` and `recordings_test.go:295`, both updated. `planner_test.go` `TestStandInAnchor` is updated too.
  - No other caller exists (grep over `internal`, `cmd`). Covered.
- `PlanInput.AnchorCounted` (new field). The only setter is `flow.go:350`; `recordings_test.go:309` also sets it. Covered.
- `Placement.Reason` (new field).
  - Read only by the new `logger.Info` at `flow.go:353`.
  - `reportUpdateFrom` takes `plan` but no record writes `Reason`, so no record format changes.
  - The `TestPlan` and recordings comparisons clear it. Covered.
- `Snapshot.desktopLabel` (new). Used only in `flow.go` and `planner.go`. Covered.
- The stand-in fallback order changed.
  - `internal/kwinplace/doc.go:54-59` is updated.
  - The flow tests of the stand-in (`flow_test.go:693` and `:1009`) still assert their prior targets; the gate decides whether they pass.
  - The mode docs describe the normal case and stay true for a known parent: `internal/beamsetting/beamsetting.go:51-54` ("from the desktop after its parent orch's window") and `internal/desktophook/template.yaml:3` ("next (the desktops after it)").
  - Covered.
- The placement child's trace moved from the hub's logs to the worktree's logs (`placewindowchild.go:92,98`).
  - Readers: `TestPlaceWindowChild` (`placewindowchild_integration_test.go:516`) is updated.
  - `TestWindowWatch:181` reads the hub's logs for the watch child's warning. The watch child still writes there (`watchwindowchild.go:44`), so that test is still right.
  - `logsHold` changed signature, and both callers are updated.
  - `smoke_debuglog_test.go`, `watchdog_test.go` and `watchdog_integration_test.go` read the hub's logs only for other processes, so they are unaffected.
  - No doc in `docs/overview.md`, `internal/kwinplace/doc.go` or `internal/reedcli` names where the placement trace goes, so none is stale.
  - Covered.
- PATTERN rules:
  - PATTERN-lym-files: the logs directory is named through `logger.LogsDir` and `fabriclayout.HubLogsDir`, not a literal path. Complies.
  - PATTERN-child-processes: no new spawn. Complies.
  - PATTERN-daemon-wakeups: names only `parentwait.go` and `watch.go`, which the diff does not touch.
  - The directive declares no PATTERN changes.
- Commits: no `Pattern-Departure:` or `Loosened-Check:` trailers.
  - The assertion change in `TestRecordings_PlanPassesADesktopOverCapacity` (expected stand-in `b2` → `b3`, counted) follows the new behaviour. It narrows the check rather than widening it, so it is no loosened check.
  - The `Reason = ""` clearing adds a field, so it removes no prior assertion.

**Findings**

None.

**Tool calls**
1. Grep of `.md` files for stand-in, current-desktop and placement-child wording: to find docs that describe the changed fallback or the log location.
2. Grep of `docs/overview.md`, `PATTERN.md` and `pattern/` for placement and anchor rules: to find rule documents that describe the changed behaviour.
3. Grep of the `overview.md` placement lines and the `WindowPlacementNext`/`Same` docs: to check the mode descriptions against the new fallback.
4. Grep of the reedcli tests that read logs, the config templates, and the kwinplace tests that assert the fallback: to find other readers of the moved trace and of the stand-in result.
5. Grep of the `window_placement` lines in the config templates and of the fallback names in kwinplace tests: to read the mode docs and find the flow tests of the fallback.
6. Read of `flow_test.go` at 685-720 and 990-1025: to check that the stand-in flow tests still match the new fallback order.

No throwaway repositories were created.
