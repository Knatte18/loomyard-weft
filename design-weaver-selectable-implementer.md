# The tapestry implementer comment still names webster as the only value

`weaver-selectable-implementer` · Task · enhancement, weaver, loom, config · starting · Worktree-Create

## Seen

Weaver is already selectable: `internal/shedrecipe/entries_implementer.go` accepts `webster` and `weaver` for `tapestry.implementer`,
so `lym config tapestry --set implementer=weaver` switches a hub's tapestry runs to Weaver.
The template comment in `internal/loomengine/tapestry.yaml` still reads "webster, the only value", which hid this.

## Idea

Correct the comment to name both values and what each does, and state whether a task can choose its implementer through `run_settings`.
