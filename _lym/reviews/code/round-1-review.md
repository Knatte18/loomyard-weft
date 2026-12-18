---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/battencli/dobbyreads.go#childDriving
    summary: A driving child's skipped probe passes no longer resync the batten-watched marker, which the Go driver reads at every stop, so a change in whether the run's orch strand is recorded goes unseen until the next status write.
    fix: "In internal/battencli/dobbyreads.go, make childDriving also report false when the task pair's batten-watched marker (shedrun.BattenWatchedMarker(pair, shedrun.SelfRunID)) is out of step with what markBattenWatched in internal/battencli/wire.go would leave there: present with content shedrun.BattenWatchedContent(dobbyPID, BattenDir(prime, slug), battenrecipe.NameRunShed) exactly when noticesReachDriversParent(prime, pair) reports true, and absent otherwise. The dobby PID comes from the same dobbyReading the markWatched closure uses. A run whose marker is stale then gets its probe pass, and that pass's refreshWatched resyncs the marker. Add a row to TestDobbyRuns_ReadsWhatAParkedRunsSlotRestsOn for a running run under a held driver lock whose marker is stale, reading childDriving false. Unverified: whether orchcli.ParentOrchRecorded, which runParentRecorded calls, starts a process. If it does, read the recorded state from the file it consults instead, so the listing stays process-free."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: _lym/landing/summary.md
    summary: The Goal asks for the result to be measured as lym process starts and CPU seconds per hour with ten runs in flight, but no commit and not the change description carries that figure.
    fix: "Leave the code as it is and defer this finding to the run's parent. The figure needs a deployed build of this branch's tip, run by a dobby with about ten runs in flight, measured before and after; a branch checkout cannot produce it. The parent either rules the measurement out of this task's scope or files it as a board note for a measured follow-up once the change is deployed."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/battencli/dobbyreads.go:420
    summary: A failed read of the parent lock directory in childDriving fails the whole dobbyRunViews listing, so a single unreadable lock or ticket directory stops the dobby from driving any run.
    fix: "In the dobbyRunViews read closure that sets view.ChildDriving, do not return childDriving's error. Add a package-level `unreadableParentLocks logger.EpisodeSet`, next to unreadableReachedParent. On error, call unreadableParentLocks.Fail(slug, \"battencli: whether a running run's child drives is unreadable, so it keeps its probe passes\", \"slug\", slug, \"error\", err), leave view.ChildDriving false and return nil. On success, call the matching Recover. The failure then costs only that run's probe-pass saving, as batten's own lockStep already treats an unreadable lock record."
  - id: F4
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: internal/battencli/dobbyreads.go#childDriving
    summary: The skip covers only a running child under a held Go driver lock, so an llm-driven running child and a halted child whose revival is spent still cost a three-process pass on every probe tick, although their state does not change between ticks.
    fix: "The parent chooses one of two options. (a) Accept the narrowing: the template default driver is go, per internal/sheddriver/template.yaml, so that case is the dominant one. (b) Extend childDriving to the other unchanged states. For an llm-driven child that means one live-driver reading that costs no process. For a halted child it means one reading that its episode's revival is already spent and that no binary re-step is due. Neither reading exists in the listing today, so each must be built."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/battenshed/innerrun.go:896
    summary: The new running-arm wait reason says the dobby re-checks the child on each probe only while no driver holds it, but a run that a parent lock record names also keeps its probe passes under a driver.
    fix: "In runningStep, change the reason to \"inner shed run still running; dobby re-checks it on each child status write, and on each probe while no driver holds the child or a parent lock names its run\"."
  - id: F6
    severity: NIT
    class: consistency
    origin: handler
    location: internal/dobbyengine/passes.go:68
    summary: The doc comment of the boolean field RunView.ChildDriving opens with "reports that" where Go convention, which the neighbouring fields follow, is "reports whether".
    fix: "Change the first line of the comment to \"// ChildDriving reports whether the child of a running run is driving:\"."
---

### [MEDIUM] Skipped probe passes leave the batten-watched marker stale

**Location:** `internal/battencli/dobbyreads.go#childDriving`, deciding the skip at `internal/dobbyengine/passes.go:221`

**Issue:** Every Run-Shed `Call` opens with `refreshWatched` (`internal/battenshed/innerrun.go:1258`).
Through `markBattenWatched` (`internal/battencli/wire.go:826`), that call writes or removes the batten-watched marker according to `runParentRecorded` (`internal/battencli/notices.go:43`), and it writes the live dobby's PID into the marker.
The Go driver reads the marker at every stop, for `facts.Watched` and for its hand-back (`internal/sheddriver/drive.go:865`, `:1112`).
Before this diff a probe pass resynced the marker within one probe interval.
Now a driving child gets no pass until a status write, so a change in whether the run's orch strand is recorded reaches the driver's stop decision stale.
The change description's design decisions list what a probe pass still does, but they leave this sync out.
Two of the three lenses found this independently.

### [MEDIUM] The Goal's measurement is not delivered

**Location:** `_lym/landing/summary.md`

**Issue:** The Goal asks for the result to be measured as lym process starts and CPU seconds per hour with ten runs in flight.
Neither commit in the range gives a figure.
The change description says outright that none is given, because only a deployed dobby can show one.
No fix to the branch can deliver it, so the parent decides.

### [LOW] One unreadable parent lock directory stops every run

**Location:** `internal/battencli/dobbyreads.go:420`

**Issue:** `childDriving` returns the error of `runLockRecord` → `parentlock.Store.List`.
`dobbyRunViews` turns any read error into `read the run %s` for the whole listing, so a permission or I/O error on the lock or ticket directory (`internal/parentlock/store.go:374`, `:224`) now fails every tick for every run.
Before this diff the listing never read the parent lock directory.
Batten's own lock step meets the same failure with one Warn per episode and changes nothing.

### [LOW] The skip covers only one unchanged state

**Location:** `internal/battencli/dobbyreads.go#childDriving`

**Issue:** The Goal says a pass over a run whose state did not change should cost no process.
The diff builds that only for a running child that holds its Go driver lock.
A child under an `llm` driver holds no such lock (`internal/loomcli/start.go:46`), so it still gets a probe pass every interval.
So does a halted child whose revival this episode is already spent.
The change description gives reasons for keeping some of these passes, but that is the writer's claim, and no ruling settles it.

### [LOW] Wait reason understates when probes recur

**Location:** `internal/battenshed/innerrun.go:896`

**Issue:** A run that a parent lock record names keeps its probe passes even while a driver holds the child (`internal/battencli/dobbyreads.go:503`, `internal/dobbyengine/doc.go:91`).
The operator-facing reason names only the case where no driver holds the child.

### [NIT] Boolean field comment wording

**Location:** `internal/dobbyengine/passes.go:68`

**Issue:** The other boolean fields of `RunView`, such as `ChildDriverLockHeld`, open with "reports whether".
The new field opens with "reports that".

## Rejected

- No test drives the new busy arm of `drivePasses` (`drivable(run) && run.ChildDriving`). This is not a finding under the test-economy rule. If the arm broke, the loop would back off to `idleCeiling`, one minute, so a dead driver's respawn would come at most a minute late; that lands no wrong code and loses no data.
- The busy arm also keeps the loop awake for a run whose verdict waits while its child drives. Each such wake is an in-process listing with no process start, and the doc comments say so. Not a defect.
- The dobby's new driver-lock probe could collide with a Go driver that is starting. It does not: the driver takes its lock within `lock.ProbeGrace`, and the listing already probed that lock through `readRunWait`. No new risk.
- The merge-danger call of `two-way` is right. The listing record gains an untagged JSON key, and its readers tolerate unknown keys. No config meaning changes, no data is deleted and nothing is pushed outward.
