## Fixed

- `TestReceiveDependencies/AnOwnerExecutableFileIsInstalledExecutableForEveryUser`:
  the installed file came out 0700 because the process umask masked the 0755 creation mode.
  `installFile` in `internal/farmserve/dependencies.go` now sets the mode on the open file after creating it.

## Left

- `TestRunnerNamespacesAndMounts` (`disk` writable, want read-only),
  `TestRunnerMode/.../TheProcessCap` (runner exit 1),
  and `TestFarmRunGetsTheModulesItLacks/AModuleTheCallerCannotGetRunsTheTierHere` (record host `septim`).
  All three failed on the farm host, whose run directory is `/srv/lf/...` as uid 999.
  Run on this machine, `lym gate test ./internal/farmserve` and `lym gate test ./internal/gatecli` pass in full.
  The cause is in the farm host's mounts, process limits and run records, not in code this change can fix.
  I did not run the full `lym gate test --gate darn-write`; only those two packages.
