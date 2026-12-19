## Batch 01-dobby-chase-rules, attempt 1

A new top-level table test with t.Run trips the card gate's test count budget for internal/dobbyengine.
A rise is now recorded for that package (`lym gate baseline raise`), open until this task's work lands.
piecerTakesStall is false for halt and question stalls, so their first chase carries piecer: false.
Card 2 says overrunBoundOf falls back when "the row is held"; the code falls back when no phase holds the row
(held false), which is what was built.
The narrow tests the new tables cover are still in place for the package's cut card.

Reads:
- `internal/dobbyengine/chaserules.go`: nextChaseMove, stallSkipped and the chaseMove type
- `internal/dobbyengine/stallrules.go`: stopStalls, runStalls, overrunBoundOf, judgeOverrun, mediansFresh and their fact types
- `internal/dobbyengine/knockoff.go` lines 276-660: knockOffs, knockOffRun, coverStall, readRunStall and chaseStall
- `internal/dobbyengine/knockoff_test.go` lines 664-1320: the arbiter, unsettled-halt and chase precedence tables and the start of the chase wait test
- `internal/dobbyengine/runstall_test.go` lines 478-640: the row-overrun bounds, sleep, pause, restart and declared-wait subtests
