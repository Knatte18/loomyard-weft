---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "covered returns the matching package entries instead of a list of every one's run, and subtract names only the runs of entries that passed at least one package it took out. Naming every unioned entry would name a pass that covered nothing the tier skipped, such as an unrelated package entry matched by the guard step's -run filter."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The assertions are in the subtest where an --all run carries over a committed inert-only change from a whole ancestor, not in the cases asserting the every-changed-file-is-inert line. Those cases are the empty-scope path, which runs no invocation and never reaches carriesOverInert."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "The old run key is not read: main's green.go has no such field, so only builds of this unmerged branch wrote it, and an entry holding it reads as naming no run. recordPass adds the carried packages' runs only to a whole entry, since a package entry does not cover the carried packages."
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
---

# Fixer report, round 1

## Changes

- **F1, F7** (`internal/gatecli/green.go`): a green entry holds `Runs` (`runs` in `green.json`).
  Joined package entries union them, an inert carry copies the ancestor's, and a whole entry assembled from carried packages names their runs too.
  Every path that drops or narrows an invocation adds the runs behind it to `reusedFrom`.
- **F2** (`internal/gatecli/green.go`): both comments name `gate.gates.<key>.reuse` in full.
- **F3** (`run.go`, `tiers.go`, `report.go`): the run records of a partly carried tier carry `reused_from`, the first record of a rerun included.
  `lym gate report` counts them in a new `partly_carried` field, apart from `tier_runs`.
  The change description's claim is corrected.
- **F5** (`scopes_integration_test.go`): the inert-carry subtest checks the record's `reused_from` and the new entry's runs.
  A new subtest runs `--all` after a narrowed pass of the same tree, which covers F3's marking and F7's joined runs end to end.
- **F6** (`internal/gatecli/run.go`): the sentinel is `recordNotWritten`, and a run that wrote no record ends with an empty log.
  No test covers this path.
- **F9** (`pattern/PATTERN-gate-slot.md`): the Gate carry sentence allows the entries an inert-only carry writes.
- **F10** (`internal/gateslot/tiers.go`, `doc.go`): both name the reuse setting.
- `doc.go`, `runlog.go`, the report help text and `_lym/landing/summary.md` follow the changes above.
- Comment repair: the round's comment lines that broke mid-sentence are rewritten as one sentence per line, in `gatecli` and `gateslot/tiers.go`.
  No code changed, and `lym loom lint-comments` passes.

Gate: `lym gate test --tier 0 --tier 1 ./internal/gatecli ./internal/gateslot` passed on the final tree, after the comment repair.
`--tier 0 ./internal/gateslot ./cmd/lym` passed after F9 and F10.
Both added or changed scope subtests were seen to run in the tier1 log of the finding fixes.

## Self-check

All four lenses returned a report.

- S1, fix-consistency, MEDIUM, `doc.go` says a partly carried tier counts in `partly_carried` "alone": fixed.
- S2, fix-consistency, LOW, the change description's Tests section leaves out the added tests: fixed.
- S3, fix-consistency, LOW, `recordGreen`'s comment leaves out the joined runs: fixed.
- S4, fix-affected-set, LOW, the `reuses` comment names `carry: false` bare: fixed.
- fix-code-correctness: no findings.
- fix-proposal: no findings.

## Disputed

## Deferred

## Rulings
