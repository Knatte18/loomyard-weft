```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to a goal point of the board entry, and each goal point to the changes that build it.

**Decisions.** The decision record alone is the answer key. It has no `Added after Discussion` entries, so the goal points come from the board entry under `## Goal`:
- **G1:** cut fabricengine's wall with fewer git processes in its serial phase (`## Idea`).
- **G2:** mark more of its top-level tests parallel where they share no process-wide state: working directory, environment or registered replayers (`## Idea`).
- **G3:** no package split until those two levers are done and a quiet-machine measurement shows a split moves the wall (`## Idea`).
- **G4:** `TestAnchorChange` comes first: split it into parallel rows and cut git spawns in the serial tests (`## Measured since`).

**Per change:**
- **C1, `anchorchange_integration_test.go`** (`anchorMoverTemplate`, `commitAnchorTargets`, `newMoverHub`, the rows switched from `newAnchorHub` plus `AddPair(mover)` to `newMoverHub`): traces to G4 and G1. Each row's fresh `AddPair` run of git processes becomes a copy of a template built once.
- **C2, `export_test.go`** (per-root recorder registry, the `init` dispatcher, the `swapPushRecorder(t, root)` signature): traces to G2. It removes the whole-process seam swap that kept the recording tests serial.
- **C3, parallel tests:** traces to G2, and to G1 because these tests' git processes leave the serial phase. This is the `t.Parallel()` added to the tests, and to their rows, in `commit_integration_test.go`, `commit_partial_integration_test.go`, `spawn_status_integration_test.go` and `reconcile_migrates_markers_integration_test.go`, together with the `// Serial:` comments it replaces.
- **C4, `teardownlock_integration_test.go:208,227`** (calls now pass `h.Path`): forced by C2's signature change. That test stays serial.
- **C5, `reconcile_migrates_markers_integration_test.go`** (the file-header line "The tests are serial…" removed): forced by C3, which makes the line stale.
- **C6, `spawn_status_integration_test.go:31`** (doc line rewritten to "Its rows share one hub and one recorder, so they run in turn"): forced by C3. The old serial rationale is stale.

**Per decision:**
- **G1:** C1, and C3 in its effect on the serial phase.
- **G2:** C2 and C3.
- **G3:** no change, which is correct. The diff adds no package split, and the change description's "No package split" matches.
- **G4:** C1 cuts the git spawns of `TestAnchorChange`'s rows. Its "split into parallel rows" part already holds at the base: the context lines of the diff show `t.Parallel()` on `TestAnchorChange` and on every row, so nothing was left to build there. Its "cut git spawns in the serial tests" part is built by C3, which takes the recording tests and their git spawns out of the serial phase. The serial tests that remain, those using the network gate and the package hooks, get no git-spawn cut. The change description names them as the next lever.

**Findings:** none. Every change traces to a goal point or is forced by one, and no goal point is left unbuilt. No commit in the range carries a `Pattern-Departure:` trailer, and none is needed.

Tool calls: none. My inherited context already held the diff, the decision record, the commit messages and the change description.
