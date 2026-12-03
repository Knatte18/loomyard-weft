---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed prefix ended before the path, which would drop the assertion that the error names the failed file. The prefix kept runs through \"open <path>: \", which io/fs PathError.Error builds the same way on every operating system; the rest of the proposal is applied."
---

## Changes

- F1, `internal/testkit/tmuxrec/save_test.go`: the test no longer compares the whole error string.
  It requires the prefix `tmuxrec: write recording on host <host>: open <path>: ` and `errors.Is(err, fs.ErrNotExist)`.
  - Proposed change not made: a prefix ending after `on host <host>: `.
    It would stop pinning the path, and the path is portable.
  - Unverified fact named by the review (the narrowed test fails on a `Save` without the host): confirmed by red-check.
  - Windows: Go's `syscall_windows.go` `Errno.Is` maps `ERROR_PATH_NOT_FOUND` to `fs.ErrNotExist`.
    Nothing was run on Windows.
- Red-check of `TestSave_FailedWriteNamesTheHostItRanOn` (tier 0), one break per run, each shown as run and failed:
  - `%w` changed to `%v` in `Save`: failed, the message matched the prefix and did not wrap `fs.ErrNotExist`.
  - Host removed from the message: failed, the message read `tmuxrec: write recording: open …`.
  - Both breaks restored; `git diff` was empty afterwards.
- The tier 0 run of `./internal/testkit/tmuxrec` passed on the fix.
- Commits: `27b1f3f04` (the fix) and `5bad4c366` (empty; restates the `Loosened-Check` cause with its real sources, replacing the one in `27b1f3f04`).
- `_lym/landing/summary.md`: the bullet describing the test now matches the assertions; `lym loom validate-description` reported ok.

## Self-check

- fix-code-correctness, LOW, `Loosened-Check` trailer credits a Windows message table that was not read: fixed differently, by the later commit `5bad4c366`, since a commit that may be pushed is not reworded.
- fix-consistency, MEDIUM, change description still says the test pins the full error text: fixed as proposed.
- fix-proposal: no findings; its remark on the trailer duplicates the fix-code-correctness finding.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
