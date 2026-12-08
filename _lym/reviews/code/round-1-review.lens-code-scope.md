```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to a goal point of the board entry and checked every goal point for a change that builds it.

**Decisions.** The record has a `## Goal` board body and no `Added after Discussion` entries.
- **G1, anchor from the parent orch's window.** A task window counts from its parent orch's window, found through the process tree. When no client is attached or KWin shows no window, the window is left where it opens and the log says why. It never falls back to the active desktop.
- **G2, the tenter `off` reading.** Each hub's own `window_placement` decides its windows; find why tenter's window read `off`.
- **G3, no focus.** A window lym spawns never takes the focus and opens in the background on its target desktop.
- **G4, the test.** A test covers a root task under `next` and under `same`, with the prime's window off the active desktop.

**Changes and what they trace to**
- **C1, `ClientPIDs`** (`internal/reedengine/attach.go`) → G1.
- **C2, the parent orch's clients** (`internal/reedcli/placewindowchild.go`: `sessionClientPIDs`, and `ParentClients` set in `placementRequest`) → G1. Dropping `ParentTitle`, `ModeOf` and `PrimeWorktree`, and the `boardengine` import, is forced by C3.
- **C3, the process-tree anchor** (`internal/kwinplace`) → G1. It covers `planner.go` `OrchDesktop` and `windowsUpFrom`, and `flow.go` `orchAnchor`, the unanchored branch in `placeLocked` and the simplified `placeWindow`. It also deletes `parentwait.go`, `Anchor`, `StandInAnchor`, `firstHubHome` and `onlyWindowTitled`, along with the parent-wait bounds.
- **C4, no current-desktop fallback in `Plan`** (`planner.go`): an anchor that is no desktop now gives a warning instead of the current desktop, and `AnchorCounted`, `AnchorFallback` and `Homeless` are removed → G1 ("never falls back to the active desktop").
- **C5, `Fallback` renamed to `Unanchored`** (`places.go`, `ReportUpdate`, `updatePlaces`): forced by C3.
- **C6, focus hand-back** (`arm.js`: holder, fresh, focus guard, the focus-only arm when no desktop is told) → G3.
- **C7, the arm runs for every window** (`arm.go`): `ArmDesktop` and `planBeforeLaunch` now load the script under `off`, for an unanchored window and on the current desktop → G3. The doc comment edits in `runner.go` and `scripts.go` are forced by it.
- **C8, the mode-source log wording** (`windowPlacementMode`, "of this hub on this machine") → G2, as the investigation's outcome.
- **C9, `hostPlacementRequest` fields** (`internal/areacli/placewindow.go`): forced by C2 and C3, which removed `PrimeWorktree` and `ModeOf`.
- **C10, `doc.go` rewrite**: forced by C3 and C6.
- **C11, test changes**:
  - `flow_test.go` `TestFlow_PlaceCountsFromTheParentOrchWindow` → G4 and G1.
  - `TestOrchDesktop` → G1.
  - `arm_test.go` → G3.
  - `recordings_test.go` → G1.
  - `places_test.go`, `planner_test.go` `TestPlan`, `hostexits_test.go` and `placewindowchild_integration_test.go`: forced by C3, C4, C5 and C2.
  - The removed parent-wait tests: forced by C3.

**Decisions and the changes that build them**
- G1: C1, C2, C3, C4, C5.
- G2: C8. The summary records that no code makes tenter `same`; the operator sets it.
- G3: C6, C7.
- G4: C11 (`TestFlow_PlaceCountsFromTheParentOrchWindow`), with the reedcli integration test's root-task parent row. It is only partly built; see the finding.

**Findings**

1. **LOW · scope** · `internal/kwinplace/flow_test.go:24`, `TestFlow_PlaceCountsFromTheParentOrchWindow`
   G4 asks for a root task with the prime's window off the active desktop. The flow test places a window whose parent is `t9` (`flow_test.go`, `parentName = "t9"`), with a stubbed `ParentClients`. So it shows counting from "an orch window", not from the prime's.
   - The link "root task → the prime's session" is pinned only as `got.Parent == primeName` and `ParentClients != nil` (`internal/reedcli/placewindowchild_integration_test.go:213-215`).
   - No test drives `sessionClientPIDs` against the prime's session.
   - The root-task half of G4 is therefore met by name only.
   - Fix: add a sentence in the flow test's doc comment saying the parent stands for the prime, or add a row that checks `sessionClientPIDs` is pointed at the prime's worktree.

No change traces to nothing, and every goal point is built.

Tool calls: none. I created no throwaway repositories.
