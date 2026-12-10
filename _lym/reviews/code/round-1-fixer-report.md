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

# Round 1 fixer-report

## Changes

- **F1** (fixed as proposed): in `contracts/orchrole/orch-role.md`, run loop item 1 again says a new task is `draft` until released, and that released tasks start in queue order, with `lym board queue` moving one only on the operator's word.
  The park bullet again ends with "Never set or lift `parked` without the operator's word."
  The draft, queue order and parked rows are removed from the Rules cut table in `_lym/landing/summary.md`, so line 57's claim holds.
- **F2** (fixed as proposed): the `role-stop-forks.md` line of the side-file list now also fires "when you write or resume from an orch note that names an open fork".
- **F3** (fixed as proposed, the first option): the Rules cut table gains a row for the After landing bullets' "sent whatever `beam.land_notice` reads" clause.
  The recipe-list row's why now says the list only described the recipes: `ly:board` states motif, the Sketch and raddle, `board-policy` states arras, and no file the orch loads at start names sampler or hardener.
- **F4** (fixed as proposed): the Notes and orch rules bullet is restored as it read at the review base, and its row is removed from the Rules cut table.
- **F5** (fixed as proposed): `report.md` now labels the row "mail naming a landing", and a line under the table says the count overlaps the notice rows.
  The script is unchanged.
- The size figure on line 8 of `summary.md` is updated to the main file's new 362 lines and 24,605 bytes.
  `lym loom validate-description` passed.

Commits: `438ddc806` (F1, F2, F3, F4, `orch-role.md`) and `d2f157927` (F5).
The `_lym/landing/summary.md` edits are left uncommitted for the loop, since a fixer commits nothing under `_lym`.
Gate: `lym gate test ./contracts/orchrole ./internal/orchengine`, tier0: 429 passed, 0 failed.
No test was added or changed, so nothing needed a red check.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.
  Its note that the claim about sampler and hardener rests on the review alone is no finding.
  The grep of `plugins/ly/skills/board/SKILL.md` and `.claude/skills/board-policy/SKILL.md` for those names found no match.

## Disputed

None.

## Deferred

None.

## Rulings

None.
