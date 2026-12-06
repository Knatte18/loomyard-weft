# Orch role: request pointers only where a run sets the key

The orch role is read in full at every session start, so its size is paid by every orch.
This change cuts what an orch reads at start in two ways.

## What changes

- The role renders a request pointer (discussion-review, code-review, drift-judge, row reached) only when the mail can reach this orch.
  A mail can when its key is on in the orch worktree's resolved config,
  or when the run settings of a released task whose parent beam is this worktree turn it on.
  Before, every pointer rendered wherever a task's run settings could set the key.
- While any request has no pointer, the role carries one line (condition `request_unpointed`):
  a request mail that no line names comes from a run released after the render, so read the `role-*.md` file whose opening lines name it.
- Sections an orch at start rarely needs moved from `orch-role.md` into on-demand files, each named by a pointer in the role:
  `role-run-calls.md` (settling an escalation, answering a run agent, changing a run's course),
  `role-chases.md`, `role-cold-agents.md` and `role-findings.md`.
  Parts of `role-autonomy.md` and `role-beams.md` moved or were trimmed too, and `role-intake.md` and `role-triage.md` got small edits.
  The standing prohibitions (no test suite run by the orch, no edits in a task pair's worktrees, the gate rule copied into a non-fork agent's brief)
  stay in the role's working rules.
- Moved cross-references name the file they now point into.

The embedded source `orch-role.md` goes from 37,027 to 24,279 bytes.
A render is smaller still on a hub whose config and released tasks set few request keys.
The figures are of the embedded sources, not of a render on a particular hub.

## Design decisions

- `internal/orchcli/rolerequests.go` replaces the "any task may set it" test with a read of the board and the run profiles.
  A released task is one past draft that is neither done nor abandoned, and it counts only when its parent beam is the orch's worktree.
  The prime's orch sees tasks whose parent is the prime.
- A task's own run settings win over its run profile's, as at run time.
  A recipe-less task takes the recipe `board.default_recipe` names, and the old key names are moved to the current ones before the lookup.
- A task with a status already has a pair, so its parent comes from the pair's origin record (`hubgeom.ParentOf`).
  A task with no status yet takes its parent from the board's project links (`boardengine.ParentBeam`).
- The request keys are read from the worktree's config without its local override layer,
  since a task's pair never inherits that layer: a local `false` over a tracked `true` must not drop a pointer a run's mail still needs.
- Any read failure (key, board, profiles, a profile that does not resolve, a parent that does not read) turns every request on,
  so a failed read never drops a pointer the orch may need.
- `boardengine.StatusAbandoned` is declared once beside `StatusDraft`, and `siblings.go` uses it in place of the literal.
- The role's `request_unpointed` condition is filled by `RenderRoleFile` in `internal/orchengine/prompt.go`.

## To check by hand

- Standing prohibitions behind a pointer: the review flagged that rules which hold at all times could sit in an on-demand file.
  The prohibitions named above moved back into the role's working rules; check that no other rule in `role-run-calls.md`
  or the other new on-demand files is a standing prohibition an orch needs before its first trigger.
- Render the role on a hub where no request key is set and on one where a released task sets `loom.code.review_ask_parent`,
  and confirm the code-review pointer and the `request_unpointed` line appear only where expected.
- No regression comparison was run for this change.

## Merge danger

**Door:** two-way.
The role text and the on-demand file set are embedded in the binary and rendered fresh each time, so a revert restores the old role with no data to migrate.

**Blast radius:** low.
Code changes reach only the role render and a read-only scan of the board and run profiles;
a failed scan renders every pointer, as before.
The risk is textual: a rule moved to an on-demand file that an orch does not read in time.
