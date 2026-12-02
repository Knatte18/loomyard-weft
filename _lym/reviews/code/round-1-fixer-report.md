---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

# Fixer-report, code review round 1

## Changes

- F1, `internal/gatecli/report.go`: `runReportVerb` computes `reportedSlugs` first and calls `readSlugFixers` only when inside a hub with at least one slug.
  A failed read is still reported.
  Commit `gatecli: fix F1`.
- F2, `_lym/landing/summary.md`: blast radius is now `reports`; `lym loom validate-description` answers ok.
  The file is under `_lym`, so it is not committed.
- F3, `internal/reportengine/doc.go`: line 1 now also names the per-slug fixer tally `lym gate report` shows, and the fixers section says `ComputeSlugFixers` reads the refs its caller lists.
  Commits `reportengine: fix F3` and a follow-up that opens the report list with "The reports behind `lym report` are", because the self-check found "They" had lost its antecedent.
- No test was added or changed, so no red-check applies.
  `lym gate test ./internal/gatecli ./internal/reportengine` passed on tier0 (874 passed, 0 failed).
  The follow-up doc comment edit was checked with `go build ./internal/reportengine`.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: LOW, "They" in `doc.go` lost its antecedent; fixed as proposed.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
