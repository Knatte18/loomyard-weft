---
round: 2
focus:
  - "internal/boardengine/render.go#startPlacesOf and the Queue cell: does the set and order of numbered tasks match what the dobby would start (internal/dobbyengine/starts.go, Dependencies.Pending), including a depends_on slug the board no longer holds, a parent with an open front task, and a task under an adopt hold?"
  - "internal/hubgeom/beammodes.go (readBeamMode, readRootMode, BeamModes, readMaxRuns, readDesktopPlacement, readHubSettings): does each failed read cost only the value it feeds, is a beam left out only for a reason the rendered text states truthfully, and is every config key named in a message rendered as PATTERN-config-key-names requires?"
  - "internal/hubgeom/beammodes_integration_test.go: is the behaviour of a single failed read, with the other values still read, covered by a test?"
  - "internal/configcli (configcli.go including runReconcile, hubwide.go, the menu save path, boardrefresh_integration_test.go): does every config write path that can change a key the board shows re-render the board, and which of those paths, flags and BoardSettingKeys rows does a test exercise?"
  - "_lym/landing/summary.md, Merge danger section: do the door and blast radius match what the diff can do, given that a config write now calls Board.Rerender, which takes the board write lock and starts the board's background pusher?"
  - "Commit messages of the review range: does each assertion removed or widened in a test existing at the review base, including those of the beam modes render test in internal/boardengine/beammodes_test.go, have a Loosened-Check trailer naming a measured cause?"
---
