---
dispositions:
  - id: F13
    disposition: fixed
---

# Round 2 fixer-report

## Changes

- **F13** (fixed as proposed, commit `1c67c359f`):
  `contracts/stencils/autonomy/autonomy-kind-run-notice.md` classes 1 and 3 now count an owner halt or takeover, and giving a run up, as knock-offs only where the adopt or cancel row of the table `lym beam autonomy` prints reads `operator` at the level it prints.
  `contracts/stencils/autonomy/autonomy-kind-chase.md` drops the owner halt and giving a run up from the knock-off list and adds the conditioned line.
  `lym gate test ./contracts/stencils ./internal/autonomyengine` passed tier0 (158 passed, 0 failed).
  No test pins these lines, so no test changed and none was red-checked.
- Self-check follow-ups (commit `3781ec0ba`):
  - run-notice class 2 and the chase's scope-change class are conditioned the same way, on the row for filing a scope change as a board note (`ActionScopeNote`, `orch, reports` at `full`);
  - `contracts/orchrole/orch-role.md` relays an owner halt at `off` and `halts` only, and its knock-off example names a scope change or a cancel at `off` or `halts`.
  `lym gate test ./contracts/stencils ./internal/autonomyengine ./contracts/orchrole ./internal/orchengine` passed tier0 (595 passed, 0 failed).

F14 is `decision` class and stays with the parent.

## Self-check

- fix-code-correctness, MEDIUM, the conditions read the orch's own level, not the run's: disputed, premise false.
  The rows the stencils condition on (adopt, cancel, scope note) are steps the orch takes,
  and the role reads every such cell at its own worktree's level:
  `contracts/orchrole/orch-role.md:82` ("`lym beam autonomy` prints this worktree's autonomy level"), `:88-95`, and `:123` (cancel "at `off` and `halts` only when the operator asks").
  The module's routing by the run's level (`internal/autonomyengine/module.go:111`) decides only whether the orch gets the notice.
  The forward also strips the notice's level stamp (`internal/autonomyengine/forward.go:64`), and the verdict frames tell the orch never to act on it (`contracts/stencils/autonomy/autonomy-verdict-orch.md:17`), so the suggested change would point the orch at a level its instruction forbids it to read.
- fix-code-consistency and fix-proposal, MEDIUM (merged duplicate), `orch-role.md:167` relays an owner halt at every level: fixed, the relay now holds at `off` and `halts`, as the role's line 88 convention gives.
- fix-code-consistency, MEDIUM, the scope-change class is still unconditioned: fixed, conditioned on the scope-note row in both stencils.
- fix-code-consistency, LOW, `orch-role.md:194` example names a cancel as a knock-off at every level: fixed, the example now names `off` or `halts`.

## Disputed

None.

## Deferred

None.

## Rulings

None.
