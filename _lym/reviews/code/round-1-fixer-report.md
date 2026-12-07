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

## Changes

- F1: added `TestVitestJUnitContract` (tier1) and `internal/gatecli/testdata/vitestsuite`.
  It installs vitest 5.1.2 with `npm install --offline` into a temp copy of the suite, and skips without Node or that npm cache.
  Added `vitest-no-tests.xml`, its `sources.txt` line and a `TestRunTierReadsTheJUnitFile` row.
  vitest writes a JUnit file with zero tests and exits 0 on such a run, which settles the review's open point.
  The three older vitest recordings were re-recorded from the committed suite.
  Unverified fact read: Node v22.23.5 is at `~/.local/opt/node-v22.23.5-linux-x64`, and vitest is in npm's local cache.
  Node is not on the gate's default PATH, so a plain tier1 run reports this test as skipped.
  The runs here prefixed that `bin` directory to PATH.
  Red check: a renamed test in the suite and a reader that rejects an empty file made the contract test fail;
  the second also failed the `AVitestRunThatFoundNoTestPasses` row.
  The pytest contract test skipped here (no pytest for python3), so its refactor onto the shared helpers was compiled but not run.
- F2: `describe` prints ` share`, and the narrowed-scope expectations of `TestPlanTierRuns` carry it.
  Red check: removing `share: true` in `scopeInvocations` failed those rows.
- F3: restored the three loading rows of `TestLoadConfig` and corrected the change description.
  Red check: dropping the `Results` and `TestCache` copies in `decodeTier` failed all three.
  The trx no-`{args}` refusal row stays removed, recorded by a `Loosened-Check:` trailer.
- F4: `farmdoc.go` names vitest.
- F5: added the counter row to the Kinds table of `docs/languages.md`.
- F6: the change description's blast radius is `gate`; `lym loom validate-description` passes.
- F7: the vstest refusal ends with `, or no results`.
  Red check: without the appended words the `results junit on a vstest tier` row failed.
- F8: the `PATTERN.md` index line covers tier-named counter kinds.
- F9: `docs/overview.md` no longer lists counters.
- F10: dropped the three rows, with a `Loosened-Check:` trailer.
  Unverified fact read: with a stray word added for a tier with no results, tier0 of `internal/gatecli` passed and 34 tier1 tests failed.
  The go-json and vstest behaviour is therefore pinned at tier1 only.

## Gate repair

The verify gate failed `TestGofmt_ModuleFilesAreFormatted`: the F3 edit dropped a space in `internal/gateslot/config_test.go`.
Fixed with `lym loom fmt` and committed; the gofmt test and tier0 of `internal/gateslot` pass.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW, stale `PATTERN-language-table` background: fixed.
- fix-proposal, MEDIUM, the same stale background: fixed with the finding above.
- fix-proposal, LOW, "for each concern" in `docs/languages.md` takes in the counter row: fixed.
- fix-affected-set, MEDIUM, the same stale background: fixed with the findings above.
- fix-affected-set, LOW, the trx no-`{args}` row unrestored and unrecorded: fixed differently.
  The drop is recorded by a trailer instead of restoring a row that repeats the junit row's branch.

## Disputed

None.

## Deferred

None.

## Rulings

None.
