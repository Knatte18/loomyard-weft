Fixed `TestShellGuardDenies_PythonRowAsksTheHubOnAMatch/AllowedByTheHub` in a `fix:` commit.

Cause (inferred: the stub never ran, and a parallel subtest wrote and ran it): a concurrent fork held the stub `lym` open for writing, so its exec failed with "text file busy" and the hook denied.
The package's `writeExecutable` test helper now writes under `syscall.ForkLock`, and the test uses it for the stub.
No assertion changed.

Checks: the test passed with `-count=20`, and `lym gate test --gate darn-write` exited 0 with no failures (1 test skipped).

Nothing left unfixed.
Other stub writes in `hookcmd_integration_test.go` and `statusline_integration_test.go` still use plain `os.WriteFile`; the report did not list them.
