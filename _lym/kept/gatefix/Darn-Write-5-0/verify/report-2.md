The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/kwin-window-not-placed/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/reedcli.TestPlaceWindowChild/RefusedTaskMode:
internal/reedcli/placewindowchild_integration_test.go:395: still waiting for a warning naming lym config beam --set window_placement= after a minute

github.com/Knatte18/loomyard/internal/reedcli.TestRetileWindowMode:
internal/reedcli/placewindowchild_integration_test.go:256: mode("task") = "same", <nil>; want "next"

github.com/Knatte18/loomyard/internal/reedcli.TestPlacementRequest/PrimeTakesTheMachinesMode:
internal/reedcli/placewindowchild_integration_test.go:218: ModeOf(task) = "same", <nil>; want next

github.com/Knatte18/loomyard/internal/reedcli.TestPlacementRequest/TaskUnderABeamIsTitledByTheBeam:
internal/reedcli/placewindowchild_integration_test.go:218: ModeOf(task) = "same", <nil>; want next

github.com/Knatte18/loomyard/internal/reedcli.TestPlacementRequest/TaskTakesItsOwnModeUnderThePrime:
internal/reedcli/placewindowchild_integration_test.go:214: placementRequest() = parent "warp-bare", mode "same", armed "armed-plugin"; want "warp-bare", "next", "armed-plugin"
internal/reedcli/placewindowchild_integration_test.go:218: ModeOf(task) = "same", <nil>; want next

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
