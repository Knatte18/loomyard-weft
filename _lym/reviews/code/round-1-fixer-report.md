---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Wrote the proposed outcome text without its closing clause, the other notes stand: that clause is false, since parentlock-zombie-holder (95776c9ad) and tender-resume-hold-unlocked (e37d23d92) are already fixed on main. The outcome names only the two notes this change fixes."
  - id: F2
    disposition: fixed-differently
    reason: "Made the proposed os.SameFile change, then took `before` from a stat on a handle closed before the swap instead of os.Stat on the path. On Windows os.Stat saves the path and os.SameFile loads the file ID from it only at compare time (GOROOT/src/os/types_windows.go:287-298, :353), after the rename, so a path stat would make both tests fail there against the atomic replace."
---

# Round 1 fixer-report

## Changes

- **F1** (`1788022c0`): `docs/research/bug-hunt-runs.md` keeps `status: open`.
  Its `outcome`, and the `Outcome:` line of the bug-hunt-runs entry in `docs/research/README.md`, now read: open; arbiter-attempt-torn-record and decision-record-inplace-write are fixed, the arbiter records and the decision record now written through an atomic replace.
  Fixed differently: the proposed closing clause, the other notes stand, is left out, because main already carries fixes for parentlock-zombie-holder and tender-resume-hold-unlocked.
  `TestResearchPreamble_*` in `cmd/lym` pass.
- **F2** (`b86a332da`, `49a330b0d`): the `TestArbiterAttempts` subtest, renamed `a rewrite swaps in a new attempt.json and reads back the new deadline`, and `TestRestoreRecordReplacesTheFileWhole` no longer hold the record open across the rename.
  Each stats the record before and after the write and asserts `!os.SameFile`.
  The `ReadArbiterAttempt` deadline check and the `os.ReadFile` content check stay.
  The `io` and `encoding/json` imports are dropped, `TestArbiterAttempts`' doc comment gains a line on the swap, and `TestRestoreRecordReplacesTheFileWhole`'s doc comment now says only that restoring swaps in a new file.
  Fixed differently, after the self-check: `before` comes from `Stat` on a handle closed before the swap, with a comment saying why, since a path stat on Windows defers reading the file ID until the compare.
  Both commits carry `Loosened-Check` trailers for the open-reader assertions they drop.
- Red-check, run once after each F2 commit:
  with `writeArbiterJSON` changed to `os.MkdirAll` plus `os.WriteFile`, the subtest failed at `arbiter_test.go:182` with `WriteArbiterAttempt rewrote attempt.json in place; want a new file swapped in`;
  with `restoreRecord` changed to `os.WriteFile`, `TestRestoreRecordReplacesTheFileWhole` failed at `decision_test.go:68` with `restoreRecord rewrote the record in place; want a new file swapped in`.
  Both breaks were restored; `git diff` was empty afterwards.
- Not verified: a run on Windows. `GOOS=windows go vet` on both packages stops on a cgo-only dependency (`quarry/internal/cgoguard`), so it could not check them.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal, MEDIUM: a path `os.Stat` plus `os.SameFile` reports the same file on Windows after a rename, so the F2 tests would fail there against correct code. Fixed differently, with a handle stat instead of the fork's alternative of an `os.SameFile(before, before)` call, in `49a330b0d`.

## Disputed

None.

## Deferred

None.

## Rulings

None.
