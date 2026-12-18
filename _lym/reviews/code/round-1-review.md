---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    location: lymnet/farmserve/scheduler.go:473
    summary: The hold text adds the live-trim clause to every hold reason, so a free-space hold says new runs wait for a live trim to bring the caches back under the floor, which a live trim aimed at the cache bound does not do.
    fix: "In weigh, scheduler.go:473-474, replace the suffix with wording true of both reasons, such as \"; new runs wait for a trim to lift it, a live one beside the runs or a full one once the active runs end\". The prefix \"trim: \" + measured.pressure.hold stays, since scheduler_test.go and ramroot_integration_linux_test.go:316 assert it by prefix."
    origin: lens:code-correctness
  - id: F2
    severity: LOW
    class: consistency
    location: lymnet/farmwire/runmessages.go:255
    summary: The QueueReport.Hold doc says the farm holds new runs back until its holders end, but a live trim that brings the caches under their bound now lifts a trim hold while runs still hold slots.
    fix: "Change the comment at runmessages.go:255 to: \"Hold names the trim or update the farm holds new runs back for, empty while it holds none. A trim hold lasts until a trim brings the caches under their bound or the holders end; an update hold until the holders end.\""
    origin: lens:code-affected-set
  - id: F3
    severity: LOW
    class: consistency
    location: lymnet/farmserve/trim.go:159
    summary: The removeLeastRecentlyUsed doc says a build cache file a run used after the items were listed stays, but the usedSince stat at trim.go:176 and the removal at trim.go:184 are not atomic, so a use that marks the file between the two still loses it.
    fix: "Reword trim.go:159 to state what the code does: \"A build cache file whose modification time a run set after the items were listed, and before its check just ahead of removal, stays.\" The race window is the stat-to-remove gap; no code change is asked."
    origin: lens:code-correctness
  - id: F4
    severity: LOW
    class: consistency
    location: _lym/landing/summary.md:51
    summary: The Not run section says the changed tests in internal/gateslot and lymnet/farmserve were compiled and vetted but not run, yet the verify run on commit 117b2a4 ran and passed them, among them TestChooseMachine, TestScheduler and TestLiveTrimRemovesOnlyWhatARunningRunSurvivesLosingAndNoRunUsedSinceItsMark.
    fix: "In summary.md's ## Not run section, delete the line saying the changed tests were compiled and vetted but not run, and keep the line that nobody has watched a live trim on a real farm under load."
    origin: handler
  - id: F5
    severity: LOW
    class: consistency
    location: _lym/landing/summary.md:59
    summary: "The blast radius names farm, but the diff also changes where every gate tier run on a hub with a farm is placed: a wrong overrun in internal/gateslot/chooser.go sends runs to the wrong machine whether or not the farm server works."
    fix: "Change the line at summary.md:59 to \"**Blast radius:** gate\", which covers both the placement change and the farm server's admission of gate runs."
    origin: handler
---

### [LOW] Free-space hold text points a live trim at the floor

**Location:** `lymnet/farmserve/scheduler.go:473`
**Issue:** `weigh` appends "; new runs wait for a live trim to bring the caches back under it, or for the active runs to end" to every hold reason.
`pressure` (`trim.go:125-127`) also returns a hold for free space under the floor, where "it" then names the floor.
A live trim targets three quarters of the cache bound, so with caches already under that target it frees nothing, and the text promises something that does not happen.

### [LOW] QueueReport.Hold doc still says a hold lasts until the holders end

**Location:** `lymnet/farmwire/runmessages.go:255`
**Issue:** The wire type's contract reads "the farm holds new runs back for until its holders end".
With this diff, `runLiveTrim` re-weighs the queue, and a live trim that brought the caches under their bound clears the hold before the holders end (`scheduler.go:66-68`, `doc.go:307-308`).

### [LOW] removeLeastRecentlyUsed doc claims more than the recheck guarantees

**Location:** `lymnet/farmserve/trim.go:159`
**Issue:** The doc promises that a build cache file a run used after the listing stays.
The recheck is one `os.Stat` followed later by `os.Remove`.
Go marks a use with `Chtimes` before it reads the output (`cmd/go/internal/cache/cache.go:369`), so a mark that lands between the stat and the removal is missed.
The window is small and the `mtimeInterval` cut-off keeps most in-use files out of the choice, so the code is sound enough; the comment overstates it.

### [LOW] Change description says the changed tests were not run

**Location:** `_lym/landing/summary.md:51`
**Issue:** The description was written at 20:33.
The verify run `lym gate test --wait --gate darn-write --stop-on-fail` passed on commit 117b2a4 at 20:35, and its log (`.lym/verify/verify-1.log:1644`, `:7576`, `:8155`) shows `TestChooseMachine`, `TestLiveTrimRemovesOnlyWhatARunningRunSurvivesLosingAndNoRunUsedSinceItsMark` and `TestScheduler` passing.
So the description's claim that they were not run is false.

### [LOW] Blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md:59`
**Issue:** `farm` covers the scheduler and trim changes in `lymnet/farmserve`.
It does not cover `gateslot.ChooseMachine`, which now scales this machine's run times.
An overrun that comes out wrong misplaces gate tier runs on every hub with a farm, and that harm does not depend on the farm server.

## Handler review

- **Against the answer key.**
  - Goal point 1 asks to scale the local estimate by present load or by recent overrun, and the diff takes the overrun route.
    Scaling raises the estimate only: an overrun of 1 or less gives 0, which scales nothing.
    Division by zero cannot occur, and the farm estimate still uses the unscaled fallback.
    Recording `local_overrun` lets the next weighing unscale its ratio, so a steady load does not drift back to 1.
  - Goal point 2 asks for a trim from a low mark while runs keep starting.
    `pressure` marks the caches past the mark above 80 % of the bound, and `grantHeads` then starts a live trim beside the grants.
    The hold at the bound stays, and a live trim that gets under the bound lifts it.
- **Focus entry 1, live trim against granted runs.**
  The cut-off is the oldest holder's grant less Go's one-hour `mtimeInterval`.
  Holders granted in the same pass count, and later grants are newer than the cut-off.
  Only the log, Go build cache files and prebuilt binaries are eligible.
  A prebuilt binary a run holds stays through `RemovePrebuilt`.
  The only gap is the stat-to-remove race in F3.
- **Focus entry 2, scheduler state.**
  `liveTrimming` blocks a second concurrent live trim, and `liveTrimSpent` limits starts to one per change of the holders.
  The full trim waits for a running live trim, and `runLiveTrim`'s re-grant starts it afterwards, so nothing is left stuck.
  The live trim runs on `background`, outside `mu`.
  `trimLive` returns no error, and a failed listing only logs, so a failure cannot wedge the flags.
- **Focus entry 3, the overrun.**
  The load source is the run records, and records with no Choice or with `LocalRunSec` of 0 are skipped.
  `ReadRunRecords` returns records in the order of their timestamped file names, so walking backwards takes the latest.
- **Focus entry 4, tests.**
  The new rows reach a loaded host that picks the farm, plus the age, host and under-estimate exclusions.
  The new scheduler subtests reach a live trim that lifts the hold and a live trim that starts at the low mark while runs are granted.
  `trim_unix_test.go` runs at tier 0 on Linux.
  The verify log shows all of them ran.
- **Focus entry 5, docs.**
  The doc.go files, `farmroute.go` and `golang.go` match the code, apart from F1 to F3.
- **Repository rules.**
  - `farmserve` gains only a `time` import, which PATTERN-network-module allows.
  - The changed files stay under PATTERN-file-length's 1000 lines.
  - The new `local_overrun` key is `omitempty` and read tolerantly, which PATTERN-tolerant-records asks.
  - Both commits carry `Root-Cause:` trailers that name the defect each one removes.
- **Merge danger door.**
  `two-way` holds.
  The new key is optional, and a reverted binary ignores it.
  A live trim deletes only regenerable cache entries, which the old idle trim removed too.

## Rejected

- Live trim limited to the log, Go build cache files and prebuilt binaries (code-scope finding 1): the entry asks for a trim of "what no granted run uses".
  Any other item may be one a granted run was told the farm holds, so it cannot be shown unused.
  The narrowing is that rule applied, and the change description states it.
- The stat-to-remove race as a `design` defect (code-correctness finding 1): it is kept as F3 against the comment that overclaims.
  Closing the window fully would need cooperation from Go's cache, and the one-hour cut-off already keeps recently used files out of the choice.
