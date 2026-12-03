# Full autonomy: the orch releases every buildable note and draft task

Under `beam.autonomy: full` the orch made tasks only from the bug notes a `[dobby triage]` line lists.
Every enhancement note, research note and draft task waited until the operator ordered its release by hand,
so full autonomy still needed the operator to start the work.

`contracts/orchrole/role-autonomy.md` now has the orch, under `full`, release what the operator would order:

- A new section, Releasing every other note, covers every note not labelled `bug`.
  The orch reads the board on each triage line, on each landing line and on its first turn under `full`,
  groups the notes by the package their work touches, folds each group into one note with `lym board merge`,
  promotes it as a darn task whose `depends_on` names the running or released tasks sharing a module label,
  releases it and posts `[operator] released <slug>:` afterwards.
  A research note is a task of its own with profile `research`.
- A draft task outside a project is released as it stands, after its `depends_on` gains the same chaining.
- A note that waits on something outside lym stays a note:
  another machine, a credential, a recording not yet made, or a trial the operator runs by hand.
  A note that waits on another board entry is built, with that entry in `depends_on`.
- The Full autonomy section's opening states the rule once,
  replacing "Making any other task, such as a motif task or a project, stays the operator's call"
  with the narrower reservation of motif tasks, projects and raddle splits.
- The scope-change severe class now refers to the tasks full autonomy makes from notes, not only triage's.

`internal/heddleengine/board-policy.md` and `internal/heddleengine/glossary.md` say the same in the board policy's Tasks rule and the glossary's entry for a task.

## Design decisions

- Bug notes stay with the triage section and its batching: a lone bug note that is not due still waits for a later triage line.
  The new section takes every other note, so the two never bundle the same note.
- A note whose work needs a Discussion with the operator or splits into several tasks stays a note for the operator,
  and the orch makes no motif task, project or raddle split.
  This is the narrower reading of "every note it can build on its own", which names darn bundles.
- A draft task inside a project is released only with its project, whose release stays the operator's call,
  since a project's release is one release of all its draft members.
- The orch reads the board on triage lines, landing lines and its first full-autonomy turn.
  No new dobby line lists non-bug notes; those wakes already reach the orch regularly.

## Merge danger

**Door:** two-way
**Blast radius:** orch
