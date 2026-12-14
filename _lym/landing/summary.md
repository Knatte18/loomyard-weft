# Test the hub view's pull-request read end to end

`viewcli`'s `readPullRequest` turns a run's pull-request record into the inbox's pull-request item.
No test reached it, so three of its parts were untested:
showing the item only at PR-Review, dropping it once the record says the review no longer waits for the operator's word,
and the record paths it reads.
The record has one writer, `pullrequest.WriteRecord`,
and PATTERN-github-auth bars `viewcli`, its tests included, from importing `internal/pullrequest`.

## Changes

- `internal/testkit/prkit` gains `SeedRecord` and `RecordSeed`.
  They write a run's pull-request record through `pullrequest.WriteRecord`,
  so a test whose package may not import `internal/pullrequest` still reads a record that the real writer wrote.
  `RecordSeed` holds only the fields a reader decides on: number, URL and whether the review ended.
- `TestListHubs` seeds a second run at PR-Review on one of its hubs,
  and a pull-request record for that run and for the halted run at Code-Review.
  The inbox panel must show the PR-Review run's item, `pull request #7 waits for your word at PR-Review` with its link,
  and no pull request of the halted run.
  After the PR-Review run's record is rewritten with the review ended,
  the panel must still show the halted run's item and no pull-request item for #7.
  The hubs panel's inbox count goes from 1 to 2.
  `seedHaltedRun` now builds on a new `seedRun`, which seeds a batten run whose child stops at a given row on a given verdict.
- `pattern/PATTERN-github-auth.md` states that the import rule covers tests,
  that its guard reads production files alone, so review holds a test to the rule,
  and that a package reading the record through `landingshed` seeds it in its tests through `prkit`'s record seed.
  The pull-request import guard's `prkit` entry gives the seed as a second reason.
- The stand-in study under `docs/research/` still marks `prkit`'s fake of `pullrequest.API` for removal,
  and now says the record seed stays.

## Design decisions

- The seed lives in the test kit, not in a `landingshed` export.
  A production function that only tests call breaks PATTERN-test-only-code,
  and an `export_test.go` in `landingshed` is out of reach of `viewcli`'s tests.
  A hand-written JSON record would be a stand-in for a repository module's record, which PATTERN-test-stand-ins forbids.
  `prkit` is already on the import guard's allowlist, so the guard needs no new entry.
- `TestReadPullRequestFacts` in `landingshed` still covers how the record decides whether the review waits.
  The view test checks only that the view applies that decision, with an ended review as its one case.

## To check by hand

- The import rule's clause on tests reaches further than its guard, at `pattern/PATTERN-github-auth.md`.
  `TestPullRequestGuard_OnlyLandingAndTeardown` walks non-test files only, so nothing mechanical enforces the clause.
  The pattern now says so; confirm that leaving it to review is acceptable.
  The tests of `internal/testkit/ghrec` import `internal/pullrequest` without an entry on the guard's allowlist,
  so also confirm that the rule's "test fakes that serve them" is meant to cover them.

## Merge danger

**Door:** two-way
**Blast radius:** tests
