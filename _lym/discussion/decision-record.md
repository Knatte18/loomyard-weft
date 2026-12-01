## Goal

```markdown
## Seen (2026-11-30)

Line counts of the Go files in the fabric packages, from the commit before `3fbf277ca` (the foundation part) to `c600b32ab` (six of seven parts landed):

| Package | Test lines | Production lines |
|---|---|---|
| `internal/fabricengine` | 58 594 → 50 123 | 35 871 → 36 105 |
| `internal/fabriccore` (new) | 0 → 7 918 | 0 → 10 391 |
| `internal/fabriclayout` (new) | 0 → 728 | 0 → 2 297 |
| `internal/fabriccli` | 6 774 → 7 841 | 4 571 → 4 930 |
| Sum | 65 368 → 66 610 | 40 442 → 53 723 |

Fabric's test code grew by about 1 200 lines, against the restructure's added entry "The restructure cuts fabric's test code, it does not only move it".
Its production code grew by about 13 300 lines: `fabricengine` kept its size while `fabriccore` and `fabriclayout` were added beside it,
so the rules the parts moved into the core appear to still stand in the engine, or the engine gained an executor layer as large as what it gave up.
The operator holds this growth wrong: a move into the core must shrink the engine by about what the core gains.

## Idea

After the last part and the test cut land, find what in `internal/fabricengine` the core now duplicates:
rule code the core decides that the engine still decides, adapters and seams that only translate between the two, and dead paths no `main` reaches.
Delete it, so fabric's total production and test code ends below its size before the restructure, and state the before and after counts in the change description.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-01): No bug fixed: the task deletes duplicated engine code

Decision: The red-first check does not apply: the task removes fabric engine code that fabriccore duplicates and fixes no failing behaviour, so no test fails on the merge base before the change.

Rationale: The entry's bug label marks the restructure's code growth as a defect, but the fix is a deletion with behaviour unchanged; the existing tests are the guard that behaviour stays the same.

### Added after Discussion (parent, 2026-12-01): Make the confident behaviour-neutral cuts and drop the size goal

Decision: The task makes the confident behaviour-neutral deletions the audit found in internal/fabricengine (about 1k production lines: forwarders, copied structs, duplicated helpers, dead functions such as FirstParentCommits, CodeTreeAt, PushWeft and TrailerCommitsOf, the dead remote branch in removeWeftWorktree, the engine's finalize narrowing the core already decides, and doc narration of core rules), trims the tests that cover only deleted code, and states fabric's before and after production and test line counts in the change description. The goal that fabric ends below its pre-restructure size is dropped; the speculative cuts stay out.

Rationale: Operator decision in chat, 2026-12-01: the audit showed the size goal needs about 14.3k production lines cut while only about 1-1.5k are behaviour-neutral; a deeper engine redesign is a separate board note.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - add-doc-loses-error-contract (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
