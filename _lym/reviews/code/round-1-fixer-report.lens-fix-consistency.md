Task: check the fix change set for agreement with its surroundings (lens fix-consistency).

Findings

1. LOW — `run.go:459-461` field doc, with `stop.go:68`. The doc says "The next relaunch-record write that succeeds carries them, and empties it." `Stop` (`stop.go:68`) now also empties the list. It does so even when the record was already terminal and left as it was, with no wait written. F3 narrowed the doc to relaunch-record writes, and the F2 change then made `Stop` a second emptier. The doc is now stale for `Stop`.

2. LOW — `stop.go:68` against `stop.go:100-101`. The two twins disagree on the terminal-left case. `updateRelaunchRecord` keeps the held list when the record is terminal (`else if !stopped`). `Stop` clears it unconditionally on success, including the terminal-left path, where only the handle's copy holds the wait. The behaviour is defensible, because `foldUnrecordedUsageWaits(&rs)` has already put the wait into `run.state`. But the asymmetry is undocumented and one twin was changed differently from the other.

3. LOW — `Stop` doc comment, `stop.go:35-45`, and `updateRelaunchRecord`'s doc, `stop.go:71-76`. Neither mentions the new fold of held waits into the handle's copy on a reload. `Stop`'s doc says "The handle's copy of the record follows what the hold read and wrote", which no longer covers the fold or the clear.

4. LOW — `_lym/landing/summary.md`, Changes bullet 1. It says `unrecordedUsageWaits` is emptied "once a write succeeds on a record a stop has not made terminal", with no mention of `Stop`. The Changes list also omits the `Stop` change and the terminal-branch fold.

Not a finding: `wait.go:522` and `usagelimitwait.go:158` still read the held list consistently.

Tool calls:
1. `grep -rn "unrecordedUsageWaits" internal/`: to list every reader and writer of the held list, which my context lacked for files other than `stop.go`, `run.go` and the test.
