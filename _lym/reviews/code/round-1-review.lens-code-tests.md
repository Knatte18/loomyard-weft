```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each critical behaviour the diff adds or fixes, find the test that pins it, and flag test-economy problems.

**Per critical behaviour, the test that pins it:**
- **A failed `tmuxrec.Save` names the host it ran on** (the bug fix): `TestSave_FailedWriteNamesTheHostItRanOn` in `internal/testkit/tmuxrec/save_test.go:15` pins it. It is the only test that calls `Save` on a failure. The only other caller, `TestRecordings_RealTmux`, is tier2 and reaches the failure only on a run placed off the machine, so no broader test could hold this case. It is not a redundant narrow test.
- **The record command carries `--host local`, and the recordings' `source.command` agrees with it:** no test pins this. No test compares `Source.Command` with `recordCommand`; a grep of the package's tests found no use of `Source` or `Command`. This is a static command string. Breaking it re-creates a misleading save failure, but it does not land wrong code, lose data or corrupt a record, so the rubric gives no finding.
- **The `Save` branch where the hostname cannot be read:** no test. It is not critical, so no finding.

**Findings:**

1. **MEDIUM, design.** `internal/testkit/tmuxrec/save_test.go:26`. The test pins the operating system's error wording `no such file or directory`, which is the Unix text. On Windows, `os.WriteFile` into a missing directory reports `The system cannot find the path specified.`, so this tier0 test fails there.
   - Evidence that Windows runs this package: `tmuxkit.Main` has a Windows branch that runs `m.Run` (`internal/testkit/tmuxkit/tmuxkit.go:139-142`). The package's `TestMain` runs under it (`internal/testkit/tmuxrec/testmain_test.go:13`). `internal/testkit/tmuxrec/session.go:105` handles Windows' `-1` uid. Neither `save_test.go` nor `tiergate` has an OS gate.
   - Fix: assert the exact prefix `tmuxrec: write recording on host &lt;host&gt;: ` and `errors.Is(err, fs.ErrNotExist)`, not the OS text.

Not raised: the test takes its expected host from `machinename.Hostname`, the same helper `Save` calls. It reads environment data, not a formula the code repeats, and it would still catch a switch to `machinename.Name` on any host whose name differs under the hostname rule. I don't count it as tautological.

Throwaway repositories created: none.

Tool calls:
- Grepped the package's tests for `Source`, `Command`, `Save` and `Load`, and `tiergate` for OS gating, to learn which tests cover the save and the command line. The manifest lacked the other test files' contents.
- Read `tmuxkit.go:136-146` and listed the `_windows` files, to confirm that tests run on Windows. The manifest gave only the line numbers of the Windows branches.
