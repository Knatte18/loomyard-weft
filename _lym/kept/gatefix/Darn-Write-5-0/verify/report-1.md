The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/peer-own-user-runner/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/farmserve.TestHandoff/ASecondStartJoinsItsPairingToTheRunningServerAndExitsLeavingItsLiveRun:
internal/farmserve/handoff_integration_linux_test.go:108: stat of the live run's directory = stat /proc/3435963/root/tmp/lym-1000/ryevy/k1735266635/ram/lirw: no such file or directory; want it kept
internal/farmserve/farmkit.go:295: farm server stderr:

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
