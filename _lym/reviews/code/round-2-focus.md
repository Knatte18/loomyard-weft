---
round: 2
focus:
  - "internal/loomcli, every top-level test: does each one either call t.Parallel or carry a comment (at the test or once atop its file) naming the process-global state it touches, as PATTERN-test-speed asks? Look at bootstrap_test.go, arm_seed_test.go, sharedbootstrap_test.go, seedinput_test.go, step_test.go, start_driver_test.go, start_midmerge_test.go, cli_test.go, circling_test.go, validate_test.go, parity_test.go and the other test files."
  - "internal/loomcli, each test the diff marks parallel: do its body and helpers share process-wide state such as t.Setenv, t.Chdir, a swapped package variable, a cobra global like cobra.EnableTraverseRunHooks, or the logcapture swap of the process-global logger (used in looparm_test.go, looplock_test.go, landingdeps_test.go)?"
  - "_lym/landing/summary.md: do the 'What changes' counts of newly parallel tests and the 'What stays serial' account match what the diff and the package's test files show?"
---
