---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The proposed rename of the old visit directory onto the new path was not made. The old records name absolute report and reply paths inside the old directory (record.go ReportPath and ReplyPath, read by await.go), so a fixer an older build left running would write its reply to a path the move removed. rowVisitDir now keeps using the old directory for that visit when it exists."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
---

# Fixer report, code review round 1

F5 is a `decision`-class finding held by the parent, so this report leaves it out.

## What changed

Each finding group is its own commit.

- F1 (`4b1cf4037`): `gatefix-body-darn.md` and `gatefix-body-card.md` now read "Change source only, and never a path under `_lym` other than the reply file this prompt names." The "Never commit a path under `_lym`" line is unchanged.
- F2 and F4 (`50ea369f7`, then `15b2124c4`):
  - `gateFixerRecordsDir(l)` in `internal/loomcli/gatefixer.go` returns the kept row gate fixer directory, and `wiring.go` calls it.
  - `TestGateFixerRecordsDir` pins `<anchor>/_lym/kept/gatefix`.
  - `gateFixerInputs` has a `legacyRecordsDir` again, set in `wiring.go` to the run's scratch directory joined with `gatefix`.
  - `rowVisitDir` returns the old directory for a visit when it exists there, and the kept directory otherwise.
  - `TestRowVisitDir` has a row that seeds an old-root visit directory and asserts it is returned.
  - The first commit moved the directory with a rename, and the second replaced that with in-place use (see the F2 entry above).
  - The records of such a visit stay in the scratch directory, so the archive does not keep them.
- F3 (`44fcde1b2`): `keptRecordsAtTag` lists files at any depth through a recursive `filesUnderDirAtTag`. The `landed_test.go` kept-files fixture gained a `gatefix/Darn-Write-1-0/verify/records.json` file, and the first `TestListLanded` row expects it in the sorted listing.
- F6 and F7 (`3719e9aff`):
  - `FixerTally` has `Pending` and `Terminal` fields with json keys `pending` and `terminal`.
  - `add` and `merge` count them, and the markdown table has both columns.
  - `RenderFixerMarkdown` prints the count of distinct tags with a fixer.
  - `TestComputeFixers` gives one record a terminal verdict and one a pending verdict, and `wantRuns` and `wantTotal` match.
- F8 and F9 (`699703169`, then `0ff7c2251`):
  - `rowStore.markEnded` sets `EndedAt` only when it is empty and leaves the status alone. `waitThenRun` calls it in the interrupted, not-replace branch.
  - A self-check fork showed `markTerminal` would still overwrite that end time with a later poll's time. `markTerminal` now keeps a held end time.
  - `rowstore_test.go` lost the duplicate `VisitDirName` and broken-JSON `ParseRecords` assertions, and its subtests are renamed to match. It gained a `markEnded` subtest and a later-end-time mark in the `markTerminal` subtest.
- F10 (`f882e2cba`): `docs/overview.md` names the fixers report in the `internal/reportengine` line.
- Gate repair: two comments in `internal/loomcli/gatefixer.go` reached the line-length limit, the `legacyGateFixerDirName` comment and the `rowVisitDir` comment on the earlier build's visit directory.
  Each is now split at its sentence boundary, with no change to the code.

Red-checks, each run through `lym gate test --tier 0` with a `-run` filter, and each restored with `git diff` clean afterwards:
- `TestRowVisitDir`: the legacy lookup was pointed at the kept path; the adoption row failed on the returned path.
- `TestGateFixerRecordsDir`: the function was pointed at `_lym/kept`; the test failed on the path.
- `TestListLanded`: the recursion result was dropped; the first row failed on the missing kept files.
- `TestComputeFixers`: the terminal count was disabled; the runs and total comparisons failed.
- `TestRowStore/MarkEndedStoresAnEndTimeOnceAndLeavesTheRecordLive`: the empty-end-time check was removed; the subtest failed on the end time.
- `TestRowStore/MarkTerminalChangesOneRecordAndRefusesAnUnknownGuid`: the empty-end-time check was removed; the later-end-time assertion failed.

## Disputed

None.

## Deferred

None.

## Rulings

None reached this round.

## Self-check

Four forks ran, and each returned a report, saved beside this file as `round-1-fixer-report.lens-<lens>.md`.

- fix-code-correctness, MEDIUM: `markTerminal` overwrote the stored end time with a later poll's time, so F8 still overstated the time. Fixed: `markTerminal` keeps a held end time, with a test row.
- fix-code-correctness, no other findings.
- fix-consistency: no findings.
- fix-proposal, MEDIUM: moving the old visit directory leaves the records' absolute report and reply paths pointing at the removed one. Fixed differently: the old directory is used in place, as the F2 entry says.
- fix-proposal, LOW: the move skipped adoption when the kept visit directory already existed. Fixed: the legacy-first lookup has no such case.
- fix-proposal, LOW: F8 stores nothing when the wait's end time is zero. Disputed, every fix worse: no end time is known there to store (`internal/gatefixer/rowgate.go:342` takes it from the wait's result), and the review noted this as unverified. This fork-finding dispute is not listed in the frontmatter, which holds the review's findings only.
- fix-affected-set: no findings.
