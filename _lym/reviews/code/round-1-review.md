---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/listing.go#Listing
    summary: The listing record is not tied to the dobby process that is live now, so a live dobby's view can show the runs and verdicts an earlier process or another binary wrote
    fix: "Add `PID int` (json `pid`) and `StartTicks string` (json `start_ticks`) to `Listing`, and have `recordListing` in internal/dobbyengine/listing.go write `os.Getpid()` and `d.startTicks` with the runs. Change `ReadListing` to return the `Listing` itself. In `DobbyViewReader.Read` (internal/battencli/dobbyreads.go), pass the `record` it already reads from `dobbyengine.ReadState` to `r.runs`, and draw from the listing only when its PID and StartTicks equal `record.PID` and `record.StartTicks`; otherwise fall back to `readDobbyRuns`. The dobby records its PID and StartTicks in the state record at start (internal/dobbyengine/loop.go:579), before any tick. Update the `Listing`, `ReadListing` and `runs` doc comments to say the record is drawn only while its writer is the live dobby, and set the stamp in `TestDobbyViewReader_DrawsALiveDobbysRunsFromItsListing` so its live half still draws from the record."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/battencli/dobbyruns_integration_test.go#TestDobbyRuns_StartsThePusherOfOnlyAPairThisMachineOwns
    summary: No test pins that the read-only path starts no pusher and settles no code tip, the board entry's central promise; dropping the `acts != nil` guard or passing acts from `readDobbyRuns` leaves every test green
    fix: "Add a case to `TestDobbyRuns_StartsThePusherOfOnlyAPairThisMachineOwns` that reads the hub where this machine owns the pair through `readDobbyRuns` (the test is in package battencli, so the unexported function is reachable) with the same recording pusher stand-in reachable only through a non-nil `runActs`, and asserts the run is listed and no pusher start was recorded. If the stand-in cannot be reached on the nil-acts path, instead swap `DobbyRuns` for `dobbyRunViews` with a recording `runActs` in the acting rows and nil in the new row. Unverified: that the new row fails once the guard at dobbyreads.go `if acts != nil && ...` is removed; confirm by removing it locally before committing."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/battencli/dobbyreads.go#dobbyRunViews
    summary: The verdict the dobby records for a code-tip wait is judged before the same listing's settleCodeTip fetches, so the Owes cell can show a code tip owed that the settle just brought onto origin until the run is next read
    fix: "In `dobbyRunViews`, when `acts != nil`, the verdict's reason is `runfsm.ReasonCodeTip` and `settleCodeTip` returns nil, read the run again with `listing.Read(slug)` and `runfsm.Judge(records, inputs, runfsm.Aside{})` and set `view.Run` and `view.Verdict` from that reading, so the listed verdict reflects the settle. A read that fails keeps the first verdict. Add a row pinning it only if a code-tip stand-in already exists among the package's tests; otherwise name the gap in the commit message."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: internal/dobbyengine/doc.go:60
    summary: The new listing-record bullet is inserted above the line about a change the watch does not see, so that line now continues the listing bullet instead of the run re-read bullet it belongs to
    fix: "In internal/dobbyengine/doc.go, move the line `A change the watch does not see, such as a ref a fetch moved, reaches an unchanged run at the next probe tick.` back to the end of the bullet that opens `A probe tick reads every run`, directly after `It keeps the last listing's view of every other run, so a change of one run does not judge every run again.`, so the listing-record bullet follows it whole."
  - id: F5
    severity: LOW
    class: consistency
    origin: handler
    location: internal/battencli/dobbyreads.go#DobbyViewReader.Read
    summary: The board entry asks to fix a defect, a display pane and `lym beam status` acting on runs, and no commit of the range carries a Root-Cause trailer
    fix: "Give the fixer's commit a trailer naming the defect the diff removes, for example `Root-Cause: DobbyViewReader.Read listed a dobby's runs through DobbyRuns, whose listing starts each owned pair's pusher and settles its code tip, so every read of a dobby's view acted on runs.`"
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/battencli/dobbyruns_integration_test.go#TestDobbyViewReader_DrawsALiveDobbysRunsFromItsListing
    summary: Nothing pins the reader's re-probe of each listed run's driver lock; deleting the probe loop in DobbyViewReader.runs leaves the test green
    fix: "In the live half of `TestDobbyViewReader_DrawsALiveDobbysRunsFromItsListing`, hold `shedrun.DriverLock(h.Location, \"listed-only\")` with `lock.AcquireWriteLock` (released in `t.Cleanup`) while the record says `DriverLockHeld: false`, and expect `PassInFlight: true` in the wanted ViewRun."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/battencli/dobbyruns_integration_test.go#TestDobbyViewReader_DrawsALiveDobbysRunsFromItsListing
    summary: The reader's fallbacks are unpinned; the not-live half reads a hub with no runs, so a readDobbyRuns returning nil passes, and a live dobby with no record or an undecodable record is never driven
    fix: "Seed one batten run whose parent is the prime in the test's hub (status and seed, as the pusher test does) and expect its slug in the not-live read. Add steps that hold the dobby lock with the listing record removed and with the record holding invalid JSON, and expect the run-file run in each."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/dobbyengine/passes_test.go#TestDrivePasses_RecordsTheListingItRead
    summary: The write-only-when-changed guard and the retry after a failed write in recordListing are unpinned; the test changes the runs between its two ticks
    fix: "Extend `TestDrivePasses_RecordsTheListingItRead`: after the second tick, remove the record file and tick with unchanged runs, expecting `ReadListing` to report not found (the skip). Then point `h.d.geom.ListingPath` under a regular file so the write fails, tick, point it back and tick again with unchanged runs, expecting the record (the retry)."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-lym-files.md:23
    summary: The background's list of `.lym` caches names the dobby's `beam/state.json` but not the `beam/listing.json` cache the diff adds
    fix: In pattern/PATTERN-lym-files.md, in the list of caches, add the dobby's beam/listing.json (in backticks, as its neighbours are) directly after the dobby's beam/state.json, joined by "and".
---

### [MEDIUM] The listing record can come from a process that is not the live dobby

**Location:** `internal/dobbyengine/listing.go#Listing`, read in `internal/battencli/dobbyreads.go#DobbyViewReader.runs`

**Issue:** `DobbyViewReader.runs` draws from `listing.json` whenever `dobbyengine.Live` reads the lock held and the file exists.
Nothing removes the file or ties it to a process.
A restarted dobby holds the lock before its first scheduled tick, and an adopt hold, a standing anchor move or an owed catch-up skips `drivePasses` (`loop.go:798–803`), so the reader shows the earlier process's runs and verdicts for as long as the hold lasts.
A live dobby on a binary that writes no record leaves a newer binary's record frozen indefinitely.
The comments promise the live dobby's own listing ("the live dobby's next listing rewrites", "A live dobby's runs are those its listing record holds").

### [MEDIUM] The read-only path has no test that it acts on no run

**Location:** `internal/battencli/dobbyruns_integration_test.go#TestDobbyRuns_StartsThePusherOfOnlyAPairThisMachineOwns`

**Issue:** The board entry's "read without acting" rests on `readDobbyRuns` passing nil acts and the `acts != nil` guard in `dobbyRunViews`.
No test calls `readDobbyRuns` or `dobbyRunViews`, so either could regress without a red test.

### [LOW] A code-tip verdict is recorded from before the settle that follows it

**Location:** `internal/battencli/dobbyreads.go#dobbyRunViews`

**Issue:** `runfsm.Judge` runs before `settleCodeTip`, which may fetch the tip onto origin.
The removed overview path re-judged after the settle; the recorded verdict now says the tip is owed until the run is next read, possibly the next probe tick.

### [LOW] The doc.go passes list moves a sentence onto the wrong bullet

**Location:** `internal/dobbyengine/doc.go:60`

**Issue:** "A change the watch does not see ... reaches an unchanged run at the next probe tick" belonged to the re-read bullet; the inserted bullet now owns it, where it reads as a claim about the listing record.

### [LOW] No Root-Cause trailer for the acting-pane defect

**Location:** `internal/battencli/dobbyreads.go#DobbyViewReader.Read`

**Issue:** The board entry names a defect (a display pane acts on runs, and `lym beam status` contradicts its help); the rubric asks a commit of the range to name its root cause, and none of a17272bc1, 1a48c2d8e or 94e7f47e2 does.

### [LOW] The driver-lock re-probe is untested

**Location:** `internal/battencli/dobbyruns_integration_test.go#TestDobbyViewReader_DrawsALiveDobbysRunsFromItsListing`

**Issue:** The one field the reader refreshes is never exercised with a lock held, so the loop could go without a failing test.

### [LOW] The reader's fallbacks are untested

**Location:** `internal/battencli/dobbyruns_integration_test.go#TestDobbyViewReader_DrawsALiveDobbysRunsFromItsListing`

**Issue:** The not-live assertion is `len(got) == 0` over an empty hub, and neither the missing-record nor the undecodable-record fallback of a live dobby is driven.

### [LOW] recordListing's skip and retry are untested

**Location:** `internal/dobbyengine/passes_test.go#TestDrivePasses_RecordsTheListingItRead`

**Issue:** The test would pass if every tick wrote, which is the cost the guard exists to avoid, or if a failed write were never retried.

### [LOW] PATTERN-lym-files omits the new cache

**Location:** `pattern/PATTERN-lym-files.md:23`

**Issue:** The background enumerates the `.lym` caches, the dobby's `beam/state.json` among them, and leaves out `beam/listing.json`.

## Rejected

- `lym beam status` Long help not listing the owed push or code tip (affected-set lens): the help already omitted the Owes cell the lines drew before this diff, and it says each entry carries the structured view, which stays true.
- `docs/research/hub-services-cpu-profile.md` figures and its description of the overview: the document is a dated measurement report of two named windows; its figures claim nothing about the code after them, and its overview section is the board entry's evidence.
- Merge danger `two-way` and blast radius `dobby`: the record is a new machine-local cache that older binaries ignore and the dobby rewrites; the stale-read hazard a binary swap brings is F1, whose stamp makes a rollback safe. The beam status JSON gains only omitempty keys.
- Removed unreadable-verdict case in `overview_test.go`: the behaviour it pinned left with the code, so this is no loosened check.
- `ViewRun` owes parity with `pairteardown.ReadRun` plus `runfsm.Judge` with an empty Aside: `dobbyRunViews` judges with `runfsm.Aside{}` over the same reader, and `BuildView`'s mapping follows `runfsm.Act`'s precedence, so owned-elsewhere, paused and held runs give the same answer; the only lag is F3.
