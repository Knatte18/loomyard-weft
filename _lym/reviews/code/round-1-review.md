---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    location: internal/gatecli/invocationresults.go:554
    summary: "A pytest invocation whose temp directory could not be made passes with zero tests, though the doc comment says it fails for want of a results file."
    fix: "In `invocationResults.finish`, change the early return `if r.dir == \"\" && r.junitFile == \"\"` so it also requires `r.pytest == nil`, so a pytest invocation always reaches `r.pytest.readInvocation(r.junitFile, exit)`. With an empty `junitFile`, `readJUnitResults` fails on the empty path and `readInvocation` turns exit 0 or 5 into 1 and records an unread-file cause. `startInvocationResults` returns `run.args` unchanged and leaves `junitFile` empty when `lymtemp.MkdirTemp` fails (the vstest branch of the same function never reaches `finish` with a pytest counter), so this is the only path that leaves both fields empty for a pytest counter. Add one row to `TestRunTierReadsTheJUnitFile` only if a failing `lymtemp.MkdirTemp` can be driven there without a new seam; otherwise add none, since the case is a corner of a cheap pure path. Unverified: whether the test package can make `lymtemp.MkdirTemp` fail."
  - id: F2
    severity: LOW
    class: scope
    location: internal/gatecli/testdata/junit/sources.txt:1
    summary: "Each recording's sources line names no pytest version, which the record's PATTERN-test-stand-ins constraint requires beside command and date."
    fix: "In each of the four lines of `internal/gatecli/testdata/junit/sources.txt`, replace the free-text last field with one that names the pytest version the rebuild follows, `pytest 9.1.1`, the version whose `_pytest/junitxml.py` the decision record's constraints say was read on disk, keeping the `rebuilt without a pytest run` mark. `recordedExitCodes` in `junit_integration_test.go` reads only fields 0 to 2, so the change breaks no reader. The record's source for the version is the decision record's pytest facts; unverified that the rebuilt files match that version's output beyond what the record states."
---

### [MEDIUM] A pytest run with no results file passes when its temp directory could not be made

**Location:** internal/gatecli/invocationresults.go:554

**Issue:** `startInvocationResults` logs a failed `lymtemp.MkdirTemp` and returns the call's `args` with no `--junit-xml` word, leaving `junitFile` and `dir` empty.
Its doc comment says "a pytest run fails for want of a results file".
`finish` then returns at its first line, since both fields are empty, and hands the command's own exit code to the tier.
A pytest that ran without the gate's option exits 0, so the tier passes with zero tests, which D3 says only the exit-5 case may do.

### [LOW] Recordings name no pytest version

**Location:** internal/gatecli/testdata/junit/sources.txt:1

**Issue:** The decision record's constraint on stand-ins asks each recording to name its command, date and pytest version.
The four lines name command, exit code and date, and the last field says only that the file was rebuilt.
The rebuilt mark is allowed, so the gap is the missing version.

## Rejected

- `internal/lymcwd/enforcement_test.go` loses an allowlist entry, which is no loosened check: the base file held the `docs/research/platform/account-dir-trials/` entry twice, and one stays, so the scan still allows that directory.
  The `internal/fslink` change removes the same kind of duplicate.
- Exit 5 reads as 0 with zero tests in the verdict, record, call exit and farm rerun cause: `readInvocation` returns the judged code to `runCommandStep` and to `runFarmAttempt` before `finishTierRun`, and the rerun check reads the record's exit.
- A farm run that timed out or failed to build sends no file and so has no verdict and reruns on this machine: D3 says a missing file gives no verdict, so the diff follows it.
- The results-chunk frame size: a 32 KiB chunk encodes to about 44 KiB of JSON, under `MaxFrameBytes` of 64 KiB, as `UpdateChunk` does.
- The protocol version bump from 9 to 10 follows from the new frame type and request field, and its three test updates land with it.
