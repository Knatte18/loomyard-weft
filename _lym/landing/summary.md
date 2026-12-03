# Full autonomy: the orch releases every buildable note, not only bugs

Under `beam.autonomy: full` the orch made tasks only from `[dobby triage]` bug notes.
Every other note and draft task waited, so the operator had to order each release by hand and full autonomy did not work as intended.
Now the orch does what the operator would order without being told.

## What changes

The change is to the orch's instructions; no Go code changes.

- `contracts/orchrole/role-autonomy.md` gains a section, Releasing every other note.
  Under `full` the orch reads the board at the start of every turn, bundles every note it can build on its own by package,
  and releases the result as `darn` tasks, enhancement and research notes alike.
  It also releases every draft task, and reports each release afterwards as it does for triage.
- A note or draft task that waits on something outside lym stays where it is:
  another machine, a credential, a recording not yet made, or a trial the operator runs by hand.
  The same holds for a wait that leads through `depends_on` to such an entry.
- Still left to the operator:
  a bench, spike or other exploration whose body states no exact cap on runs,
  a note that needs a Discussion or splits into several tasks,
  a Sketch (covered by its own promotion rule), and a note carrying `outsider_text`.
  Making a motif task, a project or a raddle split stays the operator's call.
- Tasks chain by `depends_on`: each names the running or released tasks sharing a module label,
  and the tasks the same pass releases ahead of it, so tasks touching one package run one after another.
- A bug note younger than `beam.triage_wait_h` hours stays with Triage of bug notes.
  One still a note past that age is released like any other note.
- A task in no project, a done project, the project for bundled fixes, or directly in the orch's own beam is released on its own.
  A task in any other project is released only through that project, once each draft member qualifies.
- The triage section now shares the `depends_on`, project and release rules with the new section instead of restating them.
  Its text on proposing nothing and waiting for no approval moved up to a paragraph that covers both sections.
- The severe-halt scope-change class, `orch-role.md`'s sentence on a code-fix note,
  `internal/heddleengine/board-policy.md` and the glossary's `task` entry are reworded to match.
  `board-policy.md` also says that the orch releases an exploration whose body states its run cap without approval.

## Design decisions

- Release and the report stay the orch's own act: no proposal and no approval, one `[operator] released <slug>:` line afterwards.
- Profiles follow `board-policy.md`: `research` for a study, `docs` for documentation, `solid` for a bundle or a wide change, else `light`.
  Profile `wide` is never set.
- A merge that leaves the kept note with `outsider_text` leaves the bundle a note.

## To check

- Notes filed before the autonomy setting was switched to `full` can be treated two ways:
  the new section's rules and the older triage rules do not agree on what happens to them.
  Read the two sections against each other for that case.
- No test covers these instructions; none was run.

## Merge danger

**Door:** two-way

**Blast radius:** orch

The change reaches only hubs on `beam.autonomy: full`, where the orch now releases tasks on its own.
The files are embedded instructions, so a revert restores the old behavior for later turns.
