---
round: 1
focus:
  - "internal/boardengine/board.go: does every write through boardCriticalSectionRollingBack commit exactly the paths it rendered, under its own write lock, as writePushed does through CommitWritten, and does a commit failure roll back or surface correctly?"
  - "internal/fabriccore/boltpull.go and internal/fabricengine/bolt.go: does PullThenCommitWritten commit leftover render files under the lock it holds instead of refusing, limited to render paths, so a genuinely dirty Bolt (non-render changes) is still refused?"
  - "Does the board pusher (internal/runpusher) still commit anything, or does it now only push? Check that the diff and doc.go agree on who commits, and that no call site of the old commit-in-pusher path was missed."
  - "internal/boardengine/statuspushed_integration_test.go and internal/fabriccore/boltpull_test.go: do the new and changed tests assert the commit-at-write and leftover-commit behaviours, and does any changed assertion loosen a prior check?"
  - "internal/fabriccore/action.go and internal/fabricengine/runners.go: are the small changes consistent with the new commit behaviour, and in scope against the Idea in the decision record?"
  - "Comment and doc wording in doc.go and the changed code: do comments follow the repository's comment conventions and match the behaviour the code now has?"
---

Seed focus from the decision record's Goal (the Scope, Decisions and other sections are empty) and the diff stat across eight files.
