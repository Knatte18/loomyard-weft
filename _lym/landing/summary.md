# Test the hub view's pull-request read end to end

`viewcli`'s `readPullRequest` turns a run's pull-request record into the inbox's pull-request item.
No test reached it, so three of its parts were untested:
showing the item only at PR-Review, dropping it once the record says the review no longer waits for the operator's word, and the record paths it reads.
The record has one writer, `pullrequest.WriteRecord`, and PATTERN-github-auth bars `viewcli`, its tests included, from importing `internal/pullrequest`.

## Changes

- `internal/testkit/prkit` gains `SeedRecord` and `RecordSeed`.
  They write a run's pull-request record through `pullrequest.WriteRecord`,
  so a test whose package may not import `internal/pullrequest` still reads a record that the real writer wrote.
  `RecordSeed` holds only the fields a reader decides on: number, URL and whether the review ended.
- `TestListHubs` seeds a second run on its hub, at PR-Review, and a pull-request record for it and for the halted run at Code-Review.
  The inbox panel must show the PR-Review run's item, `pull request #7 waits for your word at PR-Review` with its link, and nothing for the halted run's record.
  After the PR-Review run's record is rewritten with the review ended, the panel must show no pull-request item.
  The hubs panel's inbox count goes from 1 to 2.
  `seedHaltedRun` now builds on a new `seedRun`, which seeds a batten run whose child stops at a given row on a given verdict.
- `pattern/PATTERN-github-auth.md` states that the import rule covers tests,
  and that a package reading the record through `landingshed` seeds it in its tests through `prkit`'s record seed.
  The pull-request import guard's `prkit` entry gives that as a second reason.

## Design decisions

- The seed lives in the test kit, not in a `landingshed` export.
  A production function that only tests call breaks PATTERN-test-only-code, and an `export_test.go` in `landingshed` is out of reach of `viewcli`'s tests.
  A hand-written JSON record would be a stand-in for a repository module's record, which PATTERN-test-stand-ins forbids.
  `prkit` already imports `internal/pullrequest` under the import guard's allowlist, so the guard needs no new entry.
- `TestReadPullRequestFacts` in `landingshed` still covers every way the record decides whether the review waits.
  The view test checks only that the view applies that decision, with an ended review as its one case.

## Merge danger

**Door:** two-way
**Blast radius:** tests
