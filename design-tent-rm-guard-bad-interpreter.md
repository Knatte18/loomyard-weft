# Tented rm guard fails with bad interpreter, and git revert is refused

`tent-rm-guard-bad-interpreter` · Note · bug, shuttle

## Seen

In the lyt sandbox trial `area-trial-lyt` (report `docs/research/area-trial-lyt.md`),
`rm` of two files in `glyph-demo-greet`'s tented session failed with `/bin/sh: bad interpreter: Permission denied` from the rm guard wrapper,
and `git revert --no-commit` was refused in the same session.
The source is that run's friction note, `_lym/loom/friction/Darn-Write-2.md` in its weft worktree.

## Idea

Inside the tent, the rm guard wrapper runs: the agent policy grants execute on the interpreter its shebang names,
or the wrapper needs none.
The run also finds why `git revert --no-commit` was refused, and grants it when nothing but the tent's policy stops it.
