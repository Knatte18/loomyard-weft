```yaml
lens: code-tests
outcome: reported
```

Task: review the tests of the diff, under the code-tests lens.

**Critical behaviours and the tests that would catch a break**

- **Counting from the parent orch's window, under `next` and `same`, while the operator views another desktop.** Pinned by `TestFlow_PlaceCountsFromTheParentOrchWindow`, rows `NextStartsAfterTheOrchsDesktop` and `SameStartsOnTheOrchsDesktop` (internal/kwinplace/flow_test.go:976-977).
- **A window with no anchor stays where it opened, takes no home, and the log says why. It never falls back to the active desktop.** Pinned by the same test's `wantTarget == ""` branch (flow_test.go:1009-1019). `TestUpdatePlaces` `UnanchoredWindowTakesNoHome` (places_test.go:195) also pins it.
- **The process walk from a client up to the window that shows it.** Pinned by `TestOrchDesktop` (planner_test.go:1816-1928). The recordings test `TestRecordings_PlaceCountsFromTheRetitledOrchWindow` covers it too.
- **A plan whose anchor is no desktop leaves the window unplanned instead of using the current desktop.** Pinned by `TestPlan` `AnAnchorNamingNoDesktopIsNotPlanned` (planner_test.go:1953).
- **Arming before the launch: the focus-only arm under `off`, with no orch window, and on a plan failure, where the error is still returned.** Pinned by `TestFlow_ArmDesktop` (arm_test.go:447-495).
- **A homed window never asks for the parent orch's clients.** Pinned by `AHomedWindowStartsAtItsHomeWithoutItsParentOrch` (flow_test.go:1270). Its `clientsErr` stub would push the window to the unanchored path.
- **A root task's parent is the prime, a beam member's parent is the beam, and only a non-prime request lists clients.** Pinned by `TestPlacementRequestAndRetileWindowMode` (placewindowchild_integration_test.go:2196-2214). It checks only that `ParentClients` is non-nil, not that it names the parent's session.
- **`reedengine.ClientPIDs` and `reedcli.sessionClientPIDs`: listing the pids of the clients attached to the parent orch's session.** No test. A grep of `*_test.go` for `ClientPIDs` and `sessionClientPIDs` returns nothing. A wrong session target or format string (`#{client_pid}`, `exactSessionTarget`) would leave every task window unanchored and pass every gate.
- **arm.js focus hand-back.** No test. The change description says it runs only inside KWin.

**Findings**

1. **MEDIUM, design.** Location: `internal/reedengine/attach.go:185` (`ClientPIDs`) and `internal/reedcli/placewindowchild.go:194` (`sessionClientPIDs`).
   - Summary: nothing tests the new client listing that every anchor depends on.
   - Effect of a break: a wrong session target, a wrong format field or the wrong worktree's session makes every task window unanchored, and the regression the board entry fixes comes back silently. The flow tests stub `ParentClients`, and the integration test checks only that it is non-nil (placewindowchild_integration_test.go:2213).
   - Fix: add one tmux-tier row to an existing reedengine attach test asserting that `ClientPIDs` returns the attached client's pid. Run it as that one test through `lym gate test` with `--tier` and the reedengine package.
   - Evidence: the grep above found no test file naming either symbol.
2. **LOW, design.** Location: `internal/kwinplace/flow_test.go:978-986`.
   - Summary: five of the seven rows in `TestFlow_PlaceCountsFromTheParentOrchWindow` re-pin process-walk corners that `TestOrchDesktop`, the pure core's table, already covers.
   - Overlapping rows:
     - `AClientWhoseOwnWindowShowsIt` duplicates `AWindowOfTheClientItself` (planner_test.go:1902).
     - `NoAttachedClientLeavesTheWindow` duplicates `NoClient` (planner_test.go:1904).
     - `AnOrchWindowKWinDoesNotShowLeavesTheWindow` duplicates `NoWindowUpTheChain` (planner_test.go:1905).
     - `AnOrchWindowOnEveryDesktopLeavesTheWindow` duplicates `ATerminalOnEveryDesktop` (planner_test.go:1907).
   - Fix: keep one not-found row in the flow test, plus `AnUnlistedSessionLeavesTheWindow`, the listing failure that only `orchAnchor` handles. Drop `AClientWhoseOwnWindowShowsIt` and two of the three remaining not-found rows. `TestOrchDesktop` keeps the corners.

Tool calls:
1. Grep of the test files for `ClientPIDs`, `sessionClientPIDs` and `Unanchored`: the manifest held no search for tests of the new listing symbols.

I created no throwaway repositories.
