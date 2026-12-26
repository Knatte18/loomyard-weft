---
verdict: APPROVED
---

The diff does what the board entry asks, and no finding is kept.
I read the preamble rules against the diff and did not run `cmd/lym/researchpreamble_test.go`.

- **Selection:** sorting the reports open at `e779db993` by `date` gives the two changed reports and the eight in the note, with a clear gap before the next (2026-12-03).
  A search of the board's entries for each report's name found only this run's own note.
- **Reports left open:** each of the eight still holds a choice by its own preamble, the parts of the report read and the note.
  Spot checks agree: `EncloseAt` exists but no `enclose` verb was found under `internal/quarrycli`, and `1ae03e17f` added the card-against-card check.
  The note's statement that no archived run has used the Codex assistant since 2026-11-23 was not checked.
- **Board note:** `open-studies-choices-202612` is one note labelled `user`, with a finding, a choice and a recommendation per report.
  No proposal was seen made into a task.
- **`fixers-on-sonnet-2026-11-03`:** Bolt commit `0f8402f045d` adds `plan.fixer_model: sonnet[medium]` to `arras.yaml`, and the hub's file still holds it.
  The shipped `arras.yaml` leaves the key empty, so it falls back to `opus[medium]`.
  The Discussion fixer has no override and stays on Opus, which was the report's other recommendation, so `acted-on` holds.
- **`test-targets-bench-2026-11-07`:** the report proposes nothing to build, and `42172d7c2` replaced the package's narrow tests.
  43.9 s and 19 s (18.96 s) are both tier 1 package times of `internal/fabricengine` run alone, on a changed test set, which the outcome says.
  The untaken count is stated openly, so `declined` holds.
- **Scope and consistency:** only `status` and `outcome` changed in the reports.
  `PATTERN-research-preamble` requires the index entries to change with them, and that constraint wins over the entry's "Change only" line.
  Both index entries agree with their reports.

## Rejected

- `lens:code-affected-set` F1, NIT: the index outcomes at `docs/research/README.md:549`, `:679` and `:714` still call Sonnet fixers open.
  They belong to `acted-on` studies outside the ten open reports, the setting changed before this diff, and the entry limits the change to the chosen reports, so editing them here would be unrequested scope.
