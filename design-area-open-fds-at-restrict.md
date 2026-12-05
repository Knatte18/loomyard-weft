# A writable descriptor open when the area restricts itself keeps its rights inside the area

`area-open-fds-at-restrict` · Note · bug, process

## Seen (docs/research/platform/landlock-trials-2026-12.md, trial 7)

A descriptor opened for write before `landlock_restrict_self` keeps its rights: a new open gets `EACCES`, but a write and a truncate through the old descriptor succeed.
The closed area's design does not state that nothing opened before the restriction carries rights into the area.

## Idea

Before the area's process restricts itself, close or mark close-on-exec every descriptor it does not mean to pass into the area, and state the rule in the design.
A test opens a writable file outside the allow list before the area starts and checks that no process in the area can write through it.