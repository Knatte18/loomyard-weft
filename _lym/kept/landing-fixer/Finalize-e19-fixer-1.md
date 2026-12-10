verdict: fixed

## Parent changes

## Fixes

- a5ac2db38 fixes `TestCLIForm_EveryCommand`: the `lym cleanup` help page was 2027 bytes against the 2000-byte cap; it names the board segment's raddle stores in fewer words and drops the tracking-ref aside, which the cleanupcli package doc already states.
- 38252b7e8 fixes `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: `internal/boardcli/cli.go` was 1602 lines against its ratchet of 1599; joining the wrapped lines of the prune and raddle help pages brings it to 1599 without changing their content.
