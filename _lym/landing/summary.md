# termwindow: write the attach-line stubs before the test goes parallel

`TestAttachLine_EndsOrKeepsTheShellByAttachStatus` failed now and then:
a case saw the window line report `reed attach ended with status 126` and keep its shell, whatever the stub's own exit.
The failing runs' output shows the cause: `lym stub: /bin/sh: bad interpreter: Text file busy`.

Each parallel subtest wrote its executable stub with `os.WriteFile` while sibling subtests were forking `bash`.
A child forked while a stub was open for writing inherits that write until it execs,
and exec of a file open for writing fails with ETXTBSY.
Bash then reports status 126, so the exit-0 case keeps the shell and the exit-3 cases miss `status 3`.

The test now makes every case's directory and stub before it calls `t.Parallel()`,
and the subtests only run the window line.
A top-level test's code before `t.Parallel()` runs while no parallel test runs, so no fork can inherit the write.
Sibling tests elsewhere in the repository already write their stubs this way.

Only the test changes; the window line itself is untouched.

## Design decisions

- The fix keeps the cases parallel instead of serialising the test, since only the writes race.
- No test was added that fails before the fix:
  the race depends on another goroutine forking during a write, which no deterministic test reaches.
  The commit's `Root-Cause:` line names the defect the failing runs' output confirmed.

## Merge danger

**Door:** two-way
**Blast radius:** termwindow
