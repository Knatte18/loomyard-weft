# termwindow: write the attach-line stubs before the test goes parallel

The `a_stub_exiting_0_ends_without_the_shell` case of `TestAttachLine_EndsOrKeepsTheShellByAttachStatus` failed now and then:
the stub's exec failed with status 126, so the window line kept its shell although the stub exited 0.

The cause is ETXTBSY.
Each parallel subtest wrote its executable stub with `os.WriteFile` while sibling subtests were forking `bash`.
A child forked while a stub is open for writing inherits that write until it execs,
and exec of a file open for writing fails with ETXTBSY.
Bash then reports status 126.
The same race would also make the exit-3 cases miss `status 3`, though only the exit-0 case was seen to fail.

The test now creates every case's directory and stub before it calls `t.Parallel()`, and the subtests only run the window line.
A top-level test's code before `t.Parallel()` runs while no parallel test is running, so no fork can inherit an open write.
Only the test file `internal/termwindow/termwindow_integration_test.go` changes; the window line itself is untouched.

## Design decisions

- The cases stay parallel instead of the test being serialised, since only the stub writes race.
- The test's own `t.Parallel()` moves from the top of the function to after the stub setup.
- No test was added that fails before the fix:
  the race needs another goroutine forking during a write, so no test fails deterministically on the old code.

## Check by hand

The flake is probabilistic, so a single green run proves little.
Running `go test ./internal/termwindow -run TestAttachLine_EndsOrKeepsTheShellByAttachStatus -count=50` under load is the way to see it hold, with the tier the `tiergate.Require` call asks for enabled.
This was not run.

## Merge danger

**Door:** two-way
**Blast radius:** termwindow
