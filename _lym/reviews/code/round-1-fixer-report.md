---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The proposed outcome names the task slug `cut-fabriccli-tier0` in a repository file, which the repository does not already hold; the outcome names the cut of `internal/fabriccli` without it. The rest is as proposed."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "The proposed cell says no kept test drives these refusals, but `TestSandboxedRoleGuard` runs `clone a b c` to its usage check (internal/fabriccli/roleguard_test.go, `mutatingForms`) without asserting it; the cell says no kept test checks them. The rest is as proposed."
  - id: F7
    disposition: fixed
---

# Fixer report, round 1

## Changes

Commit `6bcc927a0`:

- F1: `docs/research/no-fake-other-modules.md` and its index entry record the two stand-ins the cut of `internal/fabriccli` removed.
- F2: `docs/research/test-cut-fault-study.md` is `acted-on`, and its outcome and index entry say what was done and that the two W10 rows are still to be added.

Commit `b5918a560`, plus `_lym/landing/summary.md`:

- F3: `anchorFake`'s `ViewActions` reports its action only once the pass readings are over.
- F4: two rows in `TestRemover`, for an `ended` report entry and for a gone worktree the local board reads done.
- F5: `anchorFake` has `passErr`, `lockErr` and `endErr`, and a new subtest of `TestChangeAnchor` holds a row for each.
- F6 and F7: the change description's row for `TestCommand_RefusesBeforeAnyHubWork` and its `Not run` section are rewritten.
  Its `What stays` list, its cases kept beyond the planned list and its test-line figure (5701) follow F4 and F5.
  `lym loom validate-description` passes.

Red checks, each a tier0 run with the covered code broken and then restored, after which `git status --short` was empty:

- `TestChangeAnchor/A_move_waits_out_passes_and_view_actions_and_takes_the_parent_lock_before_it_ends_a_dobby`:
  failed with the pass check removed from the wait loop (no wait), and with the view-action check removed (two waits).
- `TestRemover/AnEndedRunsPairIsRemovedHereOnly` and `TestRemover/AGoneWorktreeTheLocalBoardReadsDoneIsRemovedHereOnly`:
  both failed with the `EntryEnded` condition removed from `remover.run`, on the ordinary removal's request.
- `ThePassReadFails` and `TheDobbyEndFails`: each failed with its error ignored, the move reaching `apply`.
- `TheParentLockFails`: failed with its error ignored, through a panic on the nil release, not through the row's assertions.

## Self-check

No fork finding.

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
