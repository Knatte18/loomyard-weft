# Render the orch role per worktree from what its config has active

The orch role (`contracts/orchrole/orch-role.md`) and its autonomy file used to render as one fixed text for every orch,
so an orch read sections for features its worktree has switched off.
`RenderRoleFile` now takes the orch's `Paths` and reads two seams at every render:
`Paths.Autonomy` for the worktree's `beam.autonomy` level, and a new `Paths.Requests` for the request mails that can reach the orch.
The role renders again at every launch and context cycle, as before, so a config change reaches the orch's next read.

## What changes

- **Request-mail sections move to on-demand files.**
  The decision-record review, the Code-Review round review, the drift judge's rulings and the `[row reached]` brief
  are now `role-record-review.md`, `role-code-review.md`, `role-drift-judge.md` and `role-row-reached.md`.
  The role keeps one pointer line per file, inside a template condition,
  and renders it only while that mail can reach the orch.
  `orchcli` answers that from the worktree's config (`internal/orchcli/rolerequests.go`):
  a mail can reach the orch when a task's `run_settings` may set its key,
  or when the key is on in the resolved config; a key that fails to read counts as on.
  All four keys may be set per task today, so every pointer renders on every hub;
  the sections themselves are what leaves the role.
- **The settlement table renders one column.**
  `stopclass.RenderActionsAt` renders the column of one level and leaves out the rows whose cell there is `lym` or `none`.
  `role-autonomy.md` carries that column for the orch's own level;
  at `full` it keeps 23 of the table's 45 action rows.
  The whole table moves to a new `role-autonomy-levels.md`, for a notice whose `autonomy:` value differs from the orch's own level.
  `docs/overview.md`'s copy stays the whole table and is still compared with `orchengine.AutonomyTable`.
- **Chases** keep only what the orch does on each kind of chase.
  How lym times, covers and counts a stall, and when it posts one as a knock-off, leaves the role.
- **Releasing notes** points to the `board-policy` skill for bundling, profiles, a bench's cap and what waits,
  and keeps only the orch's own steps.
- **Duplicates go:**
  the other-hub and other-machine stamp rules the session's system prompt already carries;
  the triage settings, now at the top of `role-triage.md`;
  passing work to a parent orch, now a section of `role-beams.md`.
- **Escalations from a child** state once that a settle records its call, takes the brief's verb and then resumes,
  and once how Code-Review's closed scope rules a finding in scope or files it as a board note.

## Design decisions

- A nil `Paths.Requests` reads every request as able to reach the orch,
  so a caller that wires no seam renders every pointer, as a hub with every feature on does.
- The on-demand files of all request mails are always written beside the role;
  only the role's pointer to them is conditional, since the mail itself is what calls the file in.

## Sizes

Source sizes before and after this change:
`orch-role.md` goes from 44,672 to 36,553 bytes, and `role-autonomy.md` from 22,472 to 20,545 bytes before its table is filled.
The rendered autonomy file shrinks further by the table rows its level leaves out.
That falls short of halving what an orch reads at start:
the sections that remain are rules an orch on any hub follows.

## Tests

- `stopclass`: `TestRenderActionsAt` pins each level's header, a kept row and the left-out `lym` and `none` rows.
- `orchengine`: `TestRenderRoleFile_RendersWhatTheWorktreeHasActive` pins the request pointers against the seam's answer,
  and the autonomy file's column header against the level.
- `orchcli`: `TestRoleRequestKeys_NameATaskSettableKeyForEveryRequest` pins that every request names a registered key a task may set.

## Merge danger

**Door:** two-way
**Blast radius:** orch
