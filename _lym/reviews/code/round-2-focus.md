---
round: 2
focus:
  - "In the test files of internal/reedengine (realtmux_pty_other_test.go, bindings_test.go, buttonrow_test.go, lifecycle_unix_test.go, server_unix_test.go, socketfile_unix_test.go, tmuxfloor_test.go, clientflow_integration_test.go, serverflow_integration_test.go, strandflow_integration_test.go, windowflow_integration_test.go) and internal/reedcli (cli_integration_test.go, and skipOnWindows in windowflow_integration_test.go): does any test or subtest still skip on runtime.GOOS, against PATTERN-test-speed's \"No test skips by design\"? The plan's Platforms shared decision asks for such skips, and the PATTERN entry wins over it."
  - "Where OS-bound tests or subtests in internal/reedengine and internal/reedcli are declared in OS-constrained files: does each one still run on the OS it is meant for (including testCheckTmuxFloorNoProbeOnWindows), does every build still compile, and do the skips that name a missing prerequisite (tmux, shell or symlink absent, uid 0, no memory-capping systemd manager) remain?"
  - "Where single-case tier0 tests in internal/reedcli (cli_test.go, watchdog_test.go, oomnotice_test.go, removename_test.go) were folded into tables or flows, or deleted: does each assertion survive and still fail when its code is broken, including that a zero pid is never polled and that the wait returns after the third poll finds the pid gone?"
---

The first entry covers the gating concern.
The second and third check that moving and folding tests lost no coverage.
