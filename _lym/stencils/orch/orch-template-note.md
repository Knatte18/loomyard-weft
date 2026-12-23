<!-- This is the template for the handoff.
     RenderNoteTemplateFile (internal/orchengine/prompt.go) renders it to a file.
     The session fills it in at the path the handoff request names and ends its turn.
     It carries no markers.
lym-stencil: sha256=3cb5cac04e86c7f2570c7e3b2e3daa350233dd055d9dd8ed7291b1eb837cd810 build=e6b0dc58ba80d6e06b88460479f3b8910a65d50e time=2026-12-23T16:15:40Z -->
# Handoff

Runs, the board and anything else `lym` can read stay out of this handoff: the next session reads them from `lym`.
The path of an output file stays out too: whoever writes the file gets it from `lym loom output-paths`, run in the run's worktree right before writing.

## Doing now

What you are doing right now, including any fork or edit left half done, and the slug of each run whose stop an open fork investigates.

## Next step with the operator

What is agreed with the operator as the next step, if anything.

## Waiting on the operator

Questions waiting on the operator.
