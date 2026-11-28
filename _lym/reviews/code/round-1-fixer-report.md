---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

# Fixer report — code round 1

## Changes

All five findings share changed files, so they are one commit, `24dffaa04`.

- **F1:** `ignoredWork` (`internal/fabricengine/clone.go`) drops a wholly ignored directory that lists at least one file and only files of an earlier layout's lock names.
  The name test is now `isEarlierLayoutLockFile`, which both `ignoredWork` and `mayHoldWork` use.
  The expansion runs only in a store that may hold such locks, and only for a directory that no other skip already covers.
  `ResetProceedsOverTheLockFilesAnEarlierLayoutLeft` gained `_lym/runs/gone/settle-record.json.lock`.
- **F2:** the same subtest commits and pushes `_lym/runs/old/settle-record.json` and writes its `.lock` beside it.
- **F3:** the `stores` table has `mayHoldEarlierLocks`, set for the records store and the Bolt checkout, passed down to `mayHoldWork`.
  The test's two code-store lines are gone.
  Beyond the proposed change, the refusal table gained `EarlierLockFileNameInTheCodeStore`, since no other row would fail if the flag were set for the prime.
  `doc.go` and the doc comments name the two stores.
- **F4:** the refusal table gained `IgnoredDirectoryOfAnEarlierLockFileName`.
- **F5:** the summary sentence in `internal/fabricengine/doc.go` names the third exception.

A later commit, `46b886a8d`, rewraps comment lines in `clone.go` and `doc.go` that broke inside a sentence.
It changes no code.

Gate: `lym gate test --tier 0 --tier 1 ./internal/fabricengine` passed after that commit's edits.
I did not run mutations to see the new rows fail.
The sandbox suite step edited below was not run.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: LOW, the `earlierLayoutLockFiles` doc comment broke mid-phrase: fixed as proposed (`dc1af2ced`).
- fix-proposal: LOW, `tools/sandbox/SANDBOX-FABRIC-SUITE.md` still exempted the lock files in the code store: fixed as proposed (`9caf3d940`).
- fix-affected-set: LOW, the same sandbox suite sentence: merged with the fix-proposal finding, fixed as proposed (`9caf3d940`).

## Disputed

None.

## Deferred

None.

## Rulings

None.
