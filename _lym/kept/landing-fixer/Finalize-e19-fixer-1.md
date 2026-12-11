verdict: fixed

## Parent changes

## Fixes

- 10d51af30 fixes TestCLIForm_EveryCommand: the `lym board promote` Long was 2062 bytes over the 2000 cap, so the sentence on a Sketch whose body changed after its record was stored moved into the boardcli package doc; cli.go's file-length ratchet entry drops from 1533 to 1531 to match.
- ee1994dbc fixes TestCarryMovedRunSettings_FailedBoardWriteIsSkippedAndLeavesTheBoard/a_render_that_fails_after_the_save: the row pinned the old rollback on a post-save render failure, which the task's render-warning change replaced, so the row is removed with a Loosened-Check trailer; the remaining rows still pin a failed read as skipped and an unchanged board as unwritten.
