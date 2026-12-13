# Run quarry delta git under the tent freeze

`quarry-delta-git-frozen` · Note · enhancement, quarry, git

## Seen

The run git-under-tent-freeze puts every host git child in a worktree with a tented start behind tenter's freeze, through `gitexec`.
quarry's delta read, `planglyph.Delta`, is the one host git child left out:
quarry's `gitsrc` runs `exec.Command("git", ...)` itself (see the comment in `internal/planglyph/delta.go`),
so its git in a task worktree runs unfrozen.
The run accepted the gap and keeps it named as a Bound in `internal/gitexec/doc.go`.

## Idea

Compute the diff with `gitexec.Run` in lym and hand quarry the diff text,
through an entry point quarry gains for it if v0.6.0 has none,
so the delta read runs under the freeze like every other host git child.
