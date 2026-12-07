```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out (fix-proposal lens).

1. **LOW**: the F7 sentence in the four stencils (webster-body-implementer, darn-fragment-make-change, weaver-template-batch, beam-fragment-board-tidy-upkeep): "A result whose call answered `tree_changed: true`, …".
   - The first half of the condition names a case that cannot occur. `tree_changed` is set only by `answerRunGoing` (`internal/gatecli/detachfront.go`), which answers `done: false` and carries no result. `replay` only prints the stderr line.
   - After the F1 fix there is also this path: a going answer says `tree_changed: true`, the run ends before the next poll, and that poll starts a fresh run over the current tree. An agent that attaches the earlier `tree_changed` to that result would treat a current verdict as stale and run once more.
   - Only the stderr half identifies a result for the earlier tree.

2. **LOW**: the F2 change (`stillOnTree` in `internal/gatecli/green.go` now reads `verifytree.DirtyPaths` after each pass) against `internal/gatecli/doc.go`, `# Green record`.
   - That section still says "A dirty worktree, judged by `verifytree.DirtyPaths` once per call, neither reads nor writes the record."
   - The worktree is now also judged at every recorded pass, and a dirty one there writes nothing.

3. **LOW**: the F1 proposal asked the help of both verbs to say that a call starts over once the run has ended.
   - The later length-cap trim left `gate test`'s Long (`internal/gatecli/cli.go`) with only "A run still going is joined even after an edit; --restart starts over instead."
   - It no longer says that an ended run over a changed tree is started over, or that a joined run's result is for the earlier tree. The line before still says "it then prints the result".
   - `card-verify`'s Long says both, so the two verbs' help now differs.

I built no case against the F1, F2, F5 or F6 code changes. F1 does let a run that changes the tree itself (a stray file) be superseded by the next poll if it ended in between, and the rerun no longer sees that file as new. That is the behaviour from before this branch, so I do not count it as a finding.

No tool calls made and no throwaway repository created.
