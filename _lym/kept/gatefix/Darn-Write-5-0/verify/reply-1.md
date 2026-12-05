Fixed all listed failures: the `TestRunSession` subtests in `internal/farmserve/runsession_integration_linux_test.go`.

The new run directories now hold the toolchain's `.dotnet/...` directories in home by design.
The `checkCleanedUp` helper still demanded an empty home.
It now requires the home to hold exactly the toolchain home directories (from `languageHomeDirs`) and no file.
The check is no looser: a leftover file or any other directory in home still fails it.

Committed as `fix: cleaned-up run check expects the toolchain directories in the run's home`.
`lym gate test --gate darn-write` passes: tier1 1506 passed, 0 failed; tier0 204 passed.
Nothing left unfixed.
