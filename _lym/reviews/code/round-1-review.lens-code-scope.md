```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope. I traced each change in the diff to the Goal points of the board entry. The record has no `Added after Discussion` entries.

**Per change**

- **C1. Stand-in anchor falls back to the hub's first home, counted** (`StandIn`, `StandInAnchor`, `firstHubHome`, `PlanInput.AnchorCounted`, the `Plan` start-index rewrite, and the pass-through in `flow.go` `placeLocked`): traces to G1, finding why B3 was skipped, and to G2, filling the first desktop with room before spilling.
- **C2. Plan reason and placement log line** (`Placement.Reason`, the reason strings built in `Plan`, `logger.Info("kwinplace: planned the window's place", …)` in `flow.go`, and `Snapshot.desktopLabel` in `snapshot.go`): traces to G3, logging the choice and its reason.
- **C3. Placement child's trace moves to the window's worktree logs** (`SetDurableSinkDir` moved into `placeHandedWindow` in `placewindowchild.go`, with the hub-logs branch kept for a worktree that does not resolve): traces to G3, where "the run's trace logs in its task worktree" means the worktree's logs.
- **C4. `internal/kwinplace/doc.go` stand-in order and placement-log sentences**: forced by C1 and C2, whose package doc would otherwise go stale.
- **C5. Tests:**
  - `TestRecordings_PlaceFillsTheHubsFirstDesktopWithRoom` traces to G2's "test over a recorded desktop layout that has room".
  - The new `TestStandInAnchor` rows are forced by C1.
  - The `TestRecordings_PlanPassesADesktopOverCapacity` update is forced by C1's signature and behaviour change.
  - `got.Reason = ""` in `TestPlan` and in the recordings test is forced by C2.
  - The `logsHold(dir)` change and the `TestPlaceWindowChild` / `TestWindowWatch` call sites are forced by C3.
  - The `recordings_test.go` file header is forced by the new test.
- **C6. Commit 8fb092fae, re-breaking wrapped comments**: forced by C1, C2 and C4's comments. It changes no behaviour.

**Per decision**

- **G1. Find why the placement skipped B3** (planner, spill, `termwindow`, the grid count against the minimum tile size): built by C1. The cause found is the current-desktop stand-in followed by the `next` step. The commit message and the `Root-Cause:` trailer on 7e0fef46d record it. Grid count and `termwindow` needed no change once the cause was in the stand-in, and the entry asks to investigate them, not to change them.
- **G2. Fill the first desktop with room before spilling, with a test over a recorded layout with room**: built by C1 and C5's new recordings test.
- **G3. Log the placement's choice and its reason in the run's trace**: built by C2 and C3.

**Findings:** none. Every change traces to a Goal point or is forced by one that does, and every Goal point has a change that builds it.

**Tool calls:** none. My inherited context already held the decision record, both diff pieces, the commit log and the summary.

**Throwaway repositories:** none created.
