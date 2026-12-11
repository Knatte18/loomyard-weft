```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the diff's changed functions, branches, error paths and tests.

**Each function or branch, the case I ran, and the result**

- `writeArbiterJSON` (`internal/loomengine/arbiter.go:399-409`):
  - v is a populated `ArbiterAttempt` and the attempt directory is absent. `AtomicWriteBytes` runs `MkdirAll` first, so the directory comes into being and the write succeeds. Correct.
  - v is nil. `MarshalIndent` gives `null` and the write succeeds, as before. Correct.
  - `MkdirAll` fails. The error comes back wrapped as `loom: write arbiter record %q: mkdir: ...`. The old separate `create arbiter record directory` message is gone, but the error is still reported and names the path. Correct.
  - `CreateTemp` fails, for example a full disk or no permission. An error comes back and the prior file is untouched. Correct.
  - Temp `Write` fails on a full disk. The temp file is closed and removed by the defer, and the prior `attempt.json` keeps its bytes. Correct, and this is the case the Goal names.
  - Process killed after `CreateTemp`, before `Rename`. The target keeps its prior bytes and a `.tmp-*` file stays in the attempt directory. `ListArbiterAttempts` skips non-directories only at the arbiter root, and `ReadArbiterAttempt` reads only `attempt.json`, so the leftover breaks no read. Correct for this lens.
  - Killed during the first write of a fresh attempt. The directory holds only `.tmp-*`, so `ListArbiterAttempts` refuses the attempt as having no `attempt.json`. The old code left the directory empty or the file empty, which failed the same way. No regression. Correct.
  - `Rename` fails. The temp file is removed and the error comes back. Correct.
- `restoreRecord` (`internal/loomcli/decision.go:895-903`):
  - existed=true with empty prior bytes. An empty file is written atomically. Correct.
  - existed=true and the atomic write fails. The working copy keeps its current bytes, the error comes back, and callers report it with `decisionWayRestoreRecords`. Correct.
  - existed=false. This branch did not change: it removes the file, and an absent file is no error. Correct.
- The `writeRecord` closure in `newDecisionDeps` (`decision.go:1797`):
  - First write of the new record fails at `decision.go:1627`. The atomic write leaves the working copy holding the prior bytes. The rollback `writeRecord(working)` then rewrites those same bytes, which is harmless, and a failure there is reported. Correct.
  - Restore after a failed commit in `landReplace` (`writeRecord(prior)`). Same behaviour. Correct.
- New subtest in `TestArbiterAttempts` (`arbiter_test.go`, from diff hunk @@150):
  - On Linux the rename swaps the inode, so the open handle decodes the prior deadline and `ReadArbiterAttempt` returns the extended one. An in-place `os.WriteFile` truncates the same inode and the handle would read the new bytes, so the test would catch a revert. Correct on Linux.
  - On Windows, see finding 1.
- `TestRestoreRecordReplacesTheFileWhole` (`decision_test.go:42-65`): same analysis. The cleanup order closes the reader before the TempDir removal. Correct on Linux. On Windows, see finding 1.

**Findings**

1. **MEDIUM, design.**
   - Location: `internal/loomengine/arbiter_test.go` (new subtest of `TestArbiterAttempts`, diff 002 lines 47-71) and `internal/loomcli/decision_test.go:42-65` (`TestRestoreRecordReplacesTheFileWhole`).
   - Summary: both new tests rename a file over a target that another handle in the same test holds open. Go on Windows opens files with `FILE_SHARE_READ | FILE_SHARE_WRITE` only, without `FILE_SHARE_DELETE`, so the rename fails with a sharing violation and both tests fail there.
   - The repository builds and tests for Windows: it has `_windows.go` files and test skips such as `internal/sheddriver/drive_test.go:962` and `internal/beamcli/dobbydeps_integration_test.go:680`. Neither test file has a build constraint or a `runtime.GOOS` skip.
   - Evidence: `$(go env GOROOT)/src/syscall/syscall_windows.go:395` (`sharemode := uint32(FILE_SHARE_READ | FILE_SHARE_WRITE)`), and the diff hunks above.
2. **LOW, design.**
   - Location: `internal/loomengine/arbiter.go:405` and `internal/loomcli/decision.go:897,1797`.
   - Summary: on Windows, a writer now fails when any reader has the record open at that moment, where the old `os.WriteFile` succeeded because readers share write access. A concurrent `ReadArbiterAttempt` or drift read can therefore turn into a failed arbiter write or a failed replace.
   - This comes with the `fsx.AtomicWriteBytes` route the Goal mandates and matches every other caller of that helper, so it is noted rather than asked to be fixed in this diff.
   - Evidence: `internal/fsx/fsx.go` (`os.Rename(tmpPath, absPath)`) and `syscall_windows.go:395`.

No other wrong result, swallowed error or inconsistent failure state in the changed code.

Tool calls: none. Every case ran from the context I inherited. Throwaway repositories created: none.
