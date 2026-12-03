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

# Fixer report, code review round 1

## Changes

All study changes are in `docs/research/farm-dotnet-live-trial.md`.

- **F1:** Result item 2 now says what was read (the tar stream carries each file's mode, and the unpack creates each file with it under its umask)
  and what was not (whether the sent host arrived executable, and what a run on Septim may execute).
  It draws no conclusion.
  Read: `writeEntry` in `internal/farmlisten/provision.go` and in `internal/farmserve/unpack.go`.
- **F2:** L3's run log, `20261203T155748Z-tier2-792112.log` under `lym-csharp`'s gate runs, was read.
  It reports every project up to date for restore, and gives no restore or build time, only each test assembly's duration.
  A Runs note now says L3's restore, build and test times were not separated, and why.
- **F3:** The call sentence now names `--tier 0` or `--tier 2` and `--host local` or `--host farm`.
  The spellings were read from the trial sessions' records of the calls.
- **F4:** The notice is quoted with the tier left general.
  The run logs show it under both `tier0` and `tier2`.
- **F5:** `_lym/landing/summary.md` now says the warm run sent no packages and almost no tree.
  `lym loom validate-description` answered ok after the edit.

Commits: `0ac8b9ef4` (F1 to F4) and `e847db293` (self-check).
F5 touches only a `_lym` record, so it has no commit.

No test was added or changed, so nothing was red-checked.
The research docs tests in `./cmd/lym` and `./internal/lymcwd` passed through `lym gate test` after the last edit.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: LOW, the new L3 note repeated the restore fact of the note below it. Fixed.
- fix-proposal: no findings.
- fix-affected-set: no findings.

Lenses also remarked, outside the change set and so left as they are:
the note "Every later run found the projects up to date for restore" reads as covering F1 and F2, where `dotnet` never started,
and "The log holds the one shell line" leaves out the notice line the failed farm run's log also holds.

## Disputed

None.

## Deferred

None.

## Rulings

None.
