---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/battencli/dobbyreads.go:381
    summary: Reading the child status time ahead of the derivation opens a mirror race, so a child resumed between that stat and the derivation now gets a false stop line of a running run over its old blocked child.
    fix: "In dobbyRunViews, keep the stat of shedrun.StatusFile(pair, shedrun.SelfRunID) ahead of listing.Read and stat the same file again after runfsm.Judge, and again after the re-judge in the ReasonCodeTip branch. When the two times differ, the child was written during the derivation: run listing.Read and runfsm.Judge again and take the stats around that pass, up to a small fixed bound held in a named constant. If the bound is reached without two equal times, leave the run out of this tick through unreadableRunRecords.Fail, as an unreadable run is left out. The view then carries a ChildStatusModified whose status content is exactly the one Run derived from. Update the RunView.ChildStatusModified field doc in internal/dobbyengine/passes.go and the code comment at dobbyreads.go:379-380 to state that rule. Unverified: whether a test seam can reach a write between the two stats; none was found in the files read."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/runwatch.go:319
    summary: The halted exemption in watchStop trusts a child part that may be stale, so a real halted stop is never told while ReadChild keeps failing, or while the pair is absent here and Run derives from origin's child record over a remembered running child.
    fix: "In readWatchedRun, return WatchReading{}, false whenever a found child's Modified differs from run.ChildStatusModified, not only while watch.Last is nil, so a tick whose child was written after the listing owes nothing and keeps its memory. Also report whether the child part is current: true when written is false, or when the read succeeded and found the child. Pass that to watchStop as a second argument and exempt runfsm.Halted only when the child part is current and ChildRead is set. A read error, a child with no status and a nil ReadChild then count a derived halted as a stop. Update the readWatchedRun and watchStop doc comments. The existing TestRunWatch rows AChildWrittenAfterTheListingWaitsForTheNextTick and AFirstReadingOverAnOlderListingKeepsNone already expect no line on the tick whose child was written after the listing."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: internal/dobbyengine/runwatch.go:309
    summary: "The new comments claim that the child the watch holds is never older than the one Run derived from, but readWatchedRun keeps an older child after a read error, with no status, or for a child written after the listing, and Run can derive from origin's child record."
    fix: "Rewrite the claim in the watchStop doc comment at internal/dobbyengine/runwatch.go:309-311, the run watch bullet at internal/dobbyengine/doc.go:521-522 and the RunView.ChildStatusModified field doc at internal/dobbyengine/passes.go:52-53 so each states the rule the code keeps once F1 and F2 land. Say that a derived halted is no stop of its own only while the child part was read this tick, or is unchanged since a read that matched the listing. Drop the never-older wording."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/battencli/dobbyreads.go:375
    summary: The pair lookup and child stat now run before the unreadable-records skip, so a run whose records do not read and whose child stat fails with an error other than not-exist aborts the whole listing tick instead of being left out with one Warn.
    fix: "In dobbyRunViews, when lymcwd.NamedWorktree or the moved modTimeOf of the child status fails, call unreadableRunRecords.Fail for the slug with the error and continue to the next run instead of returning the error. The stat must stay ahead of listing.Read, since listing.Read reads the child status the state derives from."
---

### [BLOCKING] The reorder trades a false halted stop for a false stop of a resumed run

**Location:** `internal/battencli/dobbyreads.go:381`

**Issue:** Take a watch that told `halted; ... child blocked at X` on tick N-1, so `watch.ChildSeen` holds T0, the blocked status's time.
On tick N, `dobbyRunViews` stats the child status and gets T0.
Then the orch or operator resumes the child, writing `running` at T1, and `listing.Read` derives Run from it as `running`.
The view carries Run `running` with `ChildStatusModified` T0.
In `readWatchedRun` (`internal/dobbyengine/runwatch.go:232`) neither time moved, so the child is not read and the last child, `blocked`, is kept.
The reading {running, child blocked} differs from the last one in Run.
`watchStop` returns true through `childStopped` (`runwatch.go:324-325`), and the dedup at `runwatch.go:200` lets the line through because Run differs.
The arbiter is asked only about a halted child and does not hold a resumed one.
So the orch gets `running; batten running at Run-Shed; child blocked at X` for a run that runs.
The same pairing arises when the child is read but its time does not match the listing's (`runwatch.go:244-247`).
Before the reorder, the stat ran after the derivation, picked up T1 and made the watch read the running child.
The goal asks for a stop line only for a run that stopped, and the diff opens this path.
The change description's design decisions weigh only the block direction.

### [LOW] A stale child part hides a halted stop

**Location:** `internal/dobbyengine/runwatch.go:319`

**Issue:** `watchStop` now counts a derived halted as a stop only while `ChildRead` is false.
`readWatchedRun` keeps the last child part when the read fails (`runwatch.go:236-237`), when the child has no status, and when the child was written after the listing.
On a read error `ChildSeen` stays as it was, so each tick reads again.
While the error lasts, a halted Run over a remembered running child is never told.
Before this commit the derived state alone told it.
When the task worktree is not here, `runReader.read` derives the child from origin (`internal/pairteardown/runread.go:286`), while `readNoticeChild` reports no child (`internal/battencli/dobbynotice.go:89-91`).
The remembered `ChildRead` and `ChildState` stay, so the same stop is hidden for as long as the pair is absent.

### [LOW] The new comments claim a freshness the watch does not keep

**Location:** `internal/dobbyengine/runwatch.go:309`

**Issue:** The `watchStop` doc says that the child read there is never older than the one Run derived from.
The package doc bullet says the child read itself shows no older.
The `RunView.ChildStatusModified` doc says that a child status still written at the stat is the one Run derived from.
Each of these fails on the kept-child paths in F2.
It also fails for a Run derived from origin's child record, which the local stat does not date.

### [LOW] A failed child stat now aborts the listing where the run used to be skipped

**Location:** `internal/battencli/dobbyreads.go:375`

**Issue:** Before the commit, `lymcwd.NamedWorktree` and the child `modTimeOf` ran only for a run whose records read.
A run whose records failed was left out with one Warn per episode (`dobbyreads.go:385-388`).
Both now run first and return their error for the whole call.
A stat error on the child status, other than not-exist, would also fail `listing.Read`'s read of the same file.
Before, that run was skipped; now every run of the tick is lost on each tick while the error lasts.

## Focus verdicts

- `readWatchedRun`'s kept-child paths. With neither time moved, the child agrees with the derivation, so this path is no defect on its own, but it carries F1. A read error, no status, or a child written after the listing keeps an older child, against the new comment (F3). A halted Run over that kept child is told a tick late when the next read succeeds, and never while the read keeps failing (F2). A nil `ReadChild` leaves `ChildRead` false, so halted stays a stop.
- Child sources. With the pair here, the listing and `ReadChild` read the same local file. With the pair absent, Run can derive from origin while the watch keeps a remembered child (F2, F3).
- `dobbyRunViews` ordering. The earlier stat closes the block direction but opens the resume direction (F1). `ReadChild` pairs its content with an `os.Stat` taken before the read (`dobbynotice.go:99-110`); a write between them is caught on the next tick by the time check. `triggerFor` sees the child write one listing later, and the dobby's directory watch wakes that listing. The error behaviour changed (F4).
- Root cause. The old order explains each observed line: halted derived from `awaiting`, then the stat and the watch's read both saw the resumed `running`. Under the old order, the child-written-after-listing path could also produce such a line. The `watchStop` change covers both. The `Root-Cause:` trailer names the defect the diff touches.
- What the orch receives. A halted Run over a stale running child is told once, on the tick the child reads again: Run is unchanged and ChildState differs, so the dedup passes. The rows level posts every compared change, so the race in F1 posts a row line there too. `arbiterHoldsStop` is unaffected for halted children.
- Tests. `AHaltedStateOverAChildThatResumedIsNoStop` fails on the old `watchStop`. `AHaltedStateWithNoChildStatusIsAStop` pins the kept arm. No test fails if the reorder in `dobbyRunViews` is reverted. That is no finding under the rubric's test-economy rule, since the reorder guards no data or record.

## Rejected

- The fork's location for F1 (`runwatch.go:244-247`) and its fix of treating a mismatched read as unread: the race also arises when neither time moved and the child is not read at all, so the fix belongs in the listing. The mismatch half is kept under F2.
- The fork's fix for F4, moving the reads after the `listing.Read` error check: the stat must precede `listing.Read`, which reads the child status the state derives from.
