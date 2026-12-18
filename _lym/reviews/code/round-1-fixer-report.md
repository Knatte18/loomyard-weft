---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: Tests comes from the started-tests count of packages whose binary started, not from record.Discovered, so that F3's cached case is excluded by the same method; a package whose build failed is excluded too, since go test writes a start event for it although no binary ran.
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

## Changes

- F1, F3: the counters gain `Started()`, the tests and test binaries a run started.
  `goJSONCounter` counts a binary that never closed its package, and leaves out a cached package, one with no test files and one whose build failed;
  the `vstest` and `junit` counters return zeros.
  `runSkippedHere` records these figures as `SkippedRerun`.
  The docs of the field, `gatecli`, `docs/gate-farm.md` and `_lym/landing/summary.md` say "started".
- F3's unverified fact: a local run of the moved tests can hit the test cache.
  `mustStartTests` turns the cache off only for some tiers, so a tier with `test_cache` keeps it.
- F1's unverified fact: the killed case is tested at the counter level, with no new scripted-farm row.
- F2: the calls sentence of `lym gate report`'s help names `skipped_rerun_tests and _binaries`; the guard run passed with it.
- All three findings are in one commit, since F1 and F2 both change `internal/gatecli/report.go`; a second commit holds the self-check's fixes.

Red checks:

- `TestCounters` (tier0), with the exclusion in `Started` replaced by a skip of unclosed packages:
  the cached, build-failed and killed-binary rows failed.
- `TestFallbacksOverAScriptedFarm` (tier1), with `Tests` taken from passed plus failed:
  the row whose moved test skips here again failed with `Tests:0`, want 1.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW: the `startedTests` comment missed that a merged copies result leaves both fields zero. Fixed.
- fix-code-consistency, LOW: two comments still said the local run "ran". Fixed.
- fix-proposal: no findings.

## Disputed

## Deferred

## Rulings
