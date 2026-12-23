---
round: 2
focus:
  - "`formatFixerEdits` in internal/gatecli/fixerformat.go: when `sourceformat.CommitRewrite` fails or reports the commit as unlanded, what state are the committed and the uncommitted files left in, in the worktree and the index, and can that state change the call's exit or be laid on the cold fixer?"
  - "`formatFixerEdits` in internal/gatecli/fixerformat.go, against `Step.Run` and `putBackUnasked` in internal/sourceformat/step.go: what happens to a source file a formatter program changes without being asked, both when a requested file was also rewritten and when none was, and can any putting back overwrite uncommitted card work?"
  - "`cardFixerKit.settledTree` in internal/gatecli/fixerformat.go and its callers `fixAndRerun` and `settleLiveFixer` in internal/gatecli/detachfixer.go: does each consumer of a tree identity (the fixer guards, the run's tree.json record read by `treeChanged` in internal/gatecli/detachfront.go) get the tree it should judge, before or after the formatting?"
  - "`earlierReplyLine` in internal/gatecli/detachfixer.go and the matching claim in _lym/landing/summary.md: is each statement true on every path that prints the line, including a fixer guard failing the call after a passing re-run?"
  - "docs/languages.md, docs/overview.md, internal/gateslot/doc.go, internal/gatecli/doc.go, the docstring of `settleLiveFixer` and the comment on `CommitMessage` in internal/sourceformat/step.go: does each agree with what `gate.format` and the fixer formatting now do?"
---
