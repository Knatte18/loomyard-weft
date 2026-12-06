# Orch role: request pointers by released tasks, rare sections on demand

An orch reads `orch-role.md` whole at every start and context cycle, and `role-autonomy.md` beside it at `halts` or `full`.
The four request pointers rendered on every hub, because any task may set a request key per run.
Several large sections served events an orch at start rarely meets.

## What changes

- **Request pointers follow the released tasks.**
  `orchcli.roleRequests` now turns a request mail on when its key is on in the orch worktree's resolved config,
  or when a released task whose parent beam is the orch's worktree turns it on.
  A released task is a task past draft that is neither done nor abandoned.
  The task's own `run_settings` win over those of its run profile: the one it names, else its recipe's default profile, with a recipe-less task running `board.default_recipe`.
  The old key names in both are moved to their current names first, as the seeding step does.
  A board, run profile or task setting that fails to read turns every request on, so a failed read never drops a pointer.
- **A line for a mail from a later release.**
  The role renders on a launch or a context cycle, so a task released after the render can send a mail the role has no pointer for.
  While any pointer is left out, the new `request_unpointed` condition renders one line:
  such a mail comes from a run released after the render, and the session reads the `role-*.md` file whose opening lines name it.
- **Rarer sections move to on-demand files.**
  - `role-run-calls.md`: Escalations from a child, Questions from a run's agents, Fixing a run, and the role limits table.
  - `role-findings.md`: Where a finding goes, and the mechanics of changing the orch rules.
    The role keeps that orch rules add to it and never override it.
  - `role-chases.md`: the Chases section of `role-autonomy.md`.
  - `role-cold-agents.md`: what the piecer and the triage agent settle and how their hand-ons arrive, from `role-autonomy.md`.
    The seat table stays in `role-autonomy.md`.
  - `role-beams.md` takes A drained beam from `role-autonomy.md`.

  The role names each new file in its list, with the event that calls it in.
  The intake pointer now says the orch never starts intake on its own, which the moved finding section said before.
  `role-intake.md` names `role-findings.md` for a lym bug.
- `TestReleasedRunSettings_TurnARequestOnOnlyForAReleasedTaskOfTheOrchsBeam` covers the task states, the beam filter, profiles and the own-over-profile order.
  `TestRenderRoleFile_RendersWhatTheWorktreeHasActive` also checks that the line for a mail with no pointer renders exactly when a request is off.

Raw file sizes, from the embedded sources:

| File | Before | After |
|---|---|---|
| `orch-role.md` | 37,027 bytes | 23,825 bytes |
| `role-autonomy.md` | 20,662 bytes | 16,630 bytes |

## Design decisions

- The released tasks are read from the board and the run profiles directly, not through the per-task beam setting lookup.
  That lookup's chain serves the `beam` keys; a request key reaches a run only through its own `run_settings` and run profile, which the seeding step lays over the worktree's config.
- The fallback line names no file.
  Naming the four files there would bring back the bytes the conditional pointers save.
- Moved text is moved word for word, bar the cross-references, which now name the file a section lives in.

## To check by hand

- The aim of about half the start bytes, measured from 44,672 and 22,472 bytes, is not met.
  Rendered sizes were not measured; the raw sources fell by 17,234 bytes together.
  Releasing notes and Knock-offs, the largest sections left in `role-autonomy.md`, are read on every turn at `full`, so they stayed.
- Confirm the event lines in the role's file list call each moved section in when it is needed,
  above all `role-run-calls.md` before any escalation is settled or a run's course is changed.
- A request mail from a task released after the last render relies on the fallback line until the next context cycle re-renders the role.

## Merge danger

**Door:** two-way
**Blast radius:** orchrole
