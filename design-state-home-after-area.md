# Confirm LYM_STATE_HOME is still read now the area is gone

`state-home-after-area` · Note · bug, cwd

## Seen

`remove-closed-area` (3f489b06d) removed the closed area, which set `LYM_STATE_HOME`, but `internal/standalonestate` still reads it.
Its commit asks to confirm by hand whether that read should stay.

## Idea

Check who else sets `LYM_STATE_HOME`; drop the read and its docs if nothing does, or name the remaining setter in its doc comment.
