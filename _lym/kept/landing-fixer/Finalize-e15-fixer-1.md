verdict: fixed

## Parent changes

## Fixes

- c1bb75eab fixed `TestReadRunPulled/AHoldAnotherCloneWroteAfterTheLastPullReadsHeldWithThatMachine`: the earlier step dirtied the claimed board.json, which the pull now commits, leaving a commit whose board.json did not parse; the dirty step now dirties an unclaimed file origin also moved, so the pull still skips as dirty and leaves no commit.
- 3864814db fixed `TestCleanupVerb_RefusesOutsideThePrimeThenListsAndThenRemovesEverySeededLeftover`: each board write now commits its own files, so the fixture's own `git commit` found nothing to commit; the fixture now only pushes the writes' commits.
- 84647d751 fixed `TestEnsure_StaleWalk`: the run_settings carry is a board write that now commits board.json on top of the hub-wide commit; the test reads the hub-wide commit past "board write" commits and records the widened selection in a Loosened-Check trailer.
