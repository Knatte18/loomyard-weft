---
round: 2
focus:
  - "internal/kwinplace/places.go (Settle, updatePlaces, RecordReport) with internal/reedcli/placewindowchild.go (placementRequest): when children of several windows overlap, or a worktree is created or reopened while a child waits, can an entry be deleted, lose its title, home or order key, or be overwritten by an older window's child?"
  - "internal/kwinplace places.go, flow.go (placeLocked, reportUpdateFrom) and planner.go (Anchor, Plan): what home and order key result when the recorded home desktop no longer exists, the settled parent has no usable desktop, or a window is minimized during a grid rebuild?"
  - "internal/reedcli/window.go (handTerminalWindow): what is handed to the placement child, and what is created on disk, for a relative directory argument, a git checkout in no hub, and a directory in no worktree; does the window command still run where it ran before this change?"
  - "internal/desktophook/window.go (runWindowCommand) and its callers: does each caller's behaviour under Ctrl-C, group kill and timeout match what the answer key asks for it?"
  - "internal/kwinplace/contract_test.go against the recordings it names: does each contract test compare line kinds and the fields lym reads from a real answer with the recording, as PATTERN-test-stand-ins asks? Tier3 is not run, so read the test as code."
  - "internal/machinecli/start_test.go (newStartDeps): do the tests stand in for a repository module's behaviour, against PATTERN-test-stand-ins, and does the decision record carry a parent ruling that covers it?"
  - "Tests under internal/kwinplace, internal/reedcli and internal/desktophook: for placement-request resolution, apply-report use, cancellation during a wait, tiling-output selection by priority and lock ordering, would each test fail if the behaviour it names were removed?"
  - "PATTERN-test-only-code, PATTERN-config-key-names and PATTERN-code-conventions over the new code: any production function only tests reach, any new config key typed as a repeated literal, any doc.go sentence binding other packages?"
  - "cmd/lym/hermeticenv_test.go and any other guard test changed in the review range: is any allowlist or limit widened without a Loosened-Check trailer naming a measured cause?"
---
