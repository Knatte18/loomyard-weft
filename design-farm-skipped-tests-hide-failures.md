# Farm gate runs skip tests that fail on the local machine, so failures pass unnoticed

`farm-skipped-tests-hide-failures` · Note · bug, gate, farm

Imported from [issue #495](https://github.com/Knatte18/loomyard/issues/495).

What happened: the farm-release-swap-back agent wrote: "An sshd test on the branch was already failing on this machine, and the farm run skips it, so it had passed unnoticed since the login became the forced command."
Farm gate output also reports skips by host capability, for example: "tier1 skipped 13 tests for a missing program or host capability (first `internal/farmlive` TestTheCommandsModeRunsTheGatesOwnAttempt/TheResultCarriesWhatTheAttemptFound/TheProcessCap: commands_integration_linux_test.go:302: skipped inside a farm run: the farm run's own process cap bounds the processes this row forks...) on the farm machine septim, so those tests did not run; way forward: re-run the same command with --host local".

Why abnormal: a test that fails on the local machine stayed green through farm-routed gates for as long as the farm skipped it, and the skip notice is one line among many in a passing-looking report, so nothing made a person run it locally.

What to do: make a farm-skipped test visible in the gate verdict at the points that matter (for example the landing gate runs the skipped set locally, or the skip count is a named line in the summary), so a skip cannot hide a local failure.

Provenance: farm-release-swap-back/burler-code-r1.md, tmuxkit-closure-cut/loom-halt-2.md, tmuxkit-closure-cut/loom-halt-3.md