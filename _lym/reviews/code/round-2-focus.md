---
round: 2
focus:
  - "Log-line prefixes in internal/testkit/testmain (gitentry.go, pushers.go): does every line that internal/gateslot/runlog.go (machineFindingOpen and the neighbouring leaked-process constants, around lines 487-510) matches begin with exactly the string the constant holds, space included, and does a test pin the full opening of at least one machine-finding line?"
  - "internal/shedverbs/loop.go recordTerminatingSignals and signalDeliveryBound (commit 7e3756835): does the committed diff, the decision record and the change description agree on whether this step-loop change belongs to the task?"
  - "internal/shuttleengines/shuttleengines_test.go and cmd/lym/tierpurity_test.go: after the diff, does any test package that starts no tmux server still link internal/testkit/tmuxkit, and do pattern/PATTERN-test-isolation.md and the change description say the same as the code?"
  - "pattern/PATTERN-leaf-packages.md sections for internal/lymtemp and internal/fswatch: do the stated imports match the packages' actual imports on the branch?"
  - "_lym/landing/summary.md Merge danger: do the door and blast-radius lines match the log-format dependence the change description itself states, judged by the summary spec?"
---
