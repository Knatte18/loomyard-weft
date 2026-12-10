---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "The Measurements section now names `lym gate test --gate finalize --host local --no-carry ./cmd/lym`, its tier2 run and the package, and each row carries the passed-test count 99 (520) as the sign the finalize-only guards ran."
  - id: F2
    status: open
    answer: The arbiter's ruling asks for the load gap next to the figures in the study's outcome and in its index entry; neither text carries it at HEAD, so the finding is carried as fixer work.
  - id: F3
    status: resolved
    answer: TestWalk_FileContents now asks for ImportsOnly first, then asserts the mode-0 tree differs from it and holds the fixture's one declaration; a first-mode-wins cache fails both.
  - id: F4
    status: resolved
    answer: Each text walk has its own floor, 100 over about 220 files and 10 over about 25, beside the combined floors.
  - id: F5
    status: resolved
    answer: moduleDirsWithPrefix fails the test when no directory matches, and both guards call it.
findings:
  - id: F1
    carries: F2
    severity: MEDIUM
    class: design
    location: docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md:13
    summary: The arbiter ruled that the study's outcome and its index entry say the before runs ran beside other test runs and the after runs alone, yet both texts at HEAD still give the fall from 19.4 and 21.5 s to 7.7 and 9.0 s with no word of the load gap
    fix: "In the yaml preamble's `outcome` of `docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md`, after the line ending `fell from 19.4 and 21.5 s to 7.7 and 9.0 s.`, add a line such as `The two before runs ran beside other test runs and the two after runs ran alone, so part of the fall is load.` In `docs/research/README.md`, in the `Outcome:` line of the `test-speed-deep-analysis-2026-12-10` entry (line 473), add after `from about 20 s to 8 to 9 s` the clause `, part of it load, since the before runs ran beside other test runs and the after runs alone`. Keep the figures; the ruling does not ask for base runs to be retaken."
---

### [MEDIUM] The study and its index entry still omit the load gap the ruling asks for

**Location:** `docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md:13`, and the `Outcome:` line of `docs/research/README.md:473`

**Issue:** The record's ruling `arbiter-r1-aa5d67` keeps the before and after figures and asks that the study's outcome and its README index entry add that the before runs ran beside other test runs and the after runs ran alone.
No commit since round 1 touches either file: the preamble's outcome still reads "fell from 19.4 and 21.5 s to 7.7 and 9.0 s", and the index entry "from about 20 s to 8 to 9 s", both stated as the rank's effect.
Only the change description at `_lym/landing/summary.md:54` names the load gap, so the description, the study and the index still disagree on how much of the fall the change earned.

## Rejected

- The board entry's Measure asks for tier1 calls, while the description's command runs the finalize gate's tier2, which covers tiers 0 to 2. The tier2 run includes every tier0 guard and tier1 test the change moved, and the description names the tier it ran, so it measures the asked-for package with a superset of its tests; the description lies outside this incremental round's changed files in any case.
- The rewritten text and Go walks of the two recovery guards now skip `testdata` and the shared skip set, where the old `filepath.WalkDir` loops entered them. The only such directories under their roots, `internal/shedrecipe/testdata` and `internal/loomrecipe/testdata`, hold no `.go` file, so neither guard's scan changes.
- The after figures were taken at `a505a6549`, before the round-1 fixes added two floors and a fail-on-empty check. Those add a count comparison and one directory read to two guards, so the measured case is unchanged in any way the figures reflect.
- `lym gate test ./internal/testkit/scankit` passed at tier0, 36 of 36, including the strengthened `TestWalk_FileContents`.
