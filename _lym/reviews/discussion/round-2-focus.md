---
round: 2
exclude_lenses: []
focus:
  - "D5's internal/creelcli flow against internal/hubgeom/creelgeom.go (CreelGeometry derives socket, journal, lock, daemon log and flag directory from the hub path): which steps share a hub and daemon, which need a hub of their own because they change hub-level state, and whether each TestCreelCLI subtest's setup in internal/creelcli/cli_test.go fits that split."
  - "D4 and D5 on where each package's flows and rig live: whether every named package has the test package the record assumes (internal/creelcli's test files are package creelcli), and how support shared with internal/creelcli/smoke_llm_test.go is left."
  - "D5's internal/boardengine merge together with D7's builder caps: whether every directory given a cap keeps at least one builder call site after the change (internal/testkit/scankit/buildercalls.go floors the count at one), and whether D7's stated bound covers git run by paths the scan does not count."
  - "D6's bound, D8's map and their acceptance criteria: whether every removed top-level test, subtest and table case is accounted for by a holder that reaches the same branch, including the writers' skip-git and skip-push branches held today by internal/boardengine/statuspushed_integration_test.go."
  - "D3's move and fold lists, per package: whether each named family exists in the file named, whether it is already a pure function with a test, and whether any package needs only a fold."
---
