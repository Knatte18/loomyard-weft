---
verdict: BLOCKING
findings:
  - id: F1
    carries: F1
    severity: BLOCKING
    class: scope
    location: internal/battenshed/seamchild.go#writeRunSettings
    summary: "Issue #378's ask is still only half met. writeRunSettings no longer removes a local file it never wrote, but it still replaces the whole <module>.local.yaml of every module the prepared run settings name through WriteLocalOverride (internal/battencli/wire.go, fsx.AtomicWriteBytes), whether or not an earlier Call wrote that file. Every profile in internal/runprofile/template.yaml names loom for every recipe, so a `lym config loom --layer local` override set while the run starts is always lost. A beam or drift override, the modules in the reported case, is lost whenever the task's run_settings name that module. The change description's claim that \"an override set at any time during creation holds\" is not borne out, and internal/battenshed/doc.go and deps.go still say such a hand edit is lost."
    fix: "Make the issue's ask hold for a named module too. Either (a) in seamchild.go writeRunSettings, for each module in modules whose local file exists and is not in earlier (a file this producer never wrote), keep that file's keys: lay its keys over the prepared document key by key, write the result, and leave the module out of the record written by recordWrittenOverrides, so a later Call never removes it. This needs a new SeedChildDeps seam in internal/battenshed/deps.go that reads one module's local file, wired in internal/battencli/wire.go beside WriteLocalOverride. Unverified: which yamlengine helper lays one YAML document's keys over another's; read internal/yamlengine before choosing one. Or (b) make `lym config <module> --layer local --set` refuse in a task worktree whose run has not passed Seed-Child, with a refusal that names the row and says to retry once it is Done. With either, update the Seed-Child paragraph in internal/battenshed/doc.go and the RemoveLocalOverrides comment in deps.go to state what a named module's existing file keeps, and add a row to TestSeedChild_RunSettings where an operator's file of a named module exists before the first Call and its key survives. Then correct the #378 section of _lym/landing/summary.md to what the code does."
  - id: F3
    carries: F3
    severity: MEDIUM
    class: design
    location: internal/driftengine/verify.go#recordGuardHalt
    summary: "The re-step path that keeps the first window start can be traced, and the diff leaves it as it was. A re-step over an open session with a kept snapshot runs settleOpenSession, whose changedSince calls recordGuardHalt with returned false. When the check still names changes, the default branch records a halt with no At and keeps CheckedAt. changeTime then dates every change from OpenedAt to now. That matches both reported halts: each window ends at its own halt time (12:41:13Z, 12:42:46Z) and starts at the same opening (12:40:18Z), and the second halt tells a file written at 12:42:41Z, while no judge ran, as the judge's. The resumeJudgeSession restamp and its reorder run only after that check has passed, or after a lost snapshot that already restamped, so they change no reachable path. The new verify_test.go case pins a mark, with a guard halt and end still set over a kept snapshot, that the pass never hands resumeJudgeSession. The issue's ask, that a re-step open a new window so a stale start does not span two attempts, is not met."
    fix: "In verify.go, end the window at a halt the re-step's guard check records when no judge is running. Pass recordGuardHalt whether the judge's chair is live: settleOpenSession already probes it with d.Seats.Probe(table) in its lost-snapshot branch, so probe it in the found branch too and hand the result through changedSince. In recordGuardHalt's default branch, a not-returned check that names changes, record At as stamp(now) when no chair is live. changeTime then tells a file modified after that halt as another process's on the next re-step. Update recordGuardHalt's and changeTime's doc comments and the window paragraph of internal/driftengine/doc.go to match. Add one row to the existing TestDriftVerify open-session cases: a resume whose check names a change, then a second entry after the file is rewritten, asserting the reason says by another process. Drop the new case that calls resumeJudgeSession directly, or rebuild it through f.call(). Unverified: that a Seats.Probe call on every resume over a kept snapshot is cheap enough; the lost-snapshot branch is the only caller read."
  - id: F5
    carries: F5
    severity: MEDIUM
    class: decision
    location: internal/reportengine/landed.go#ListLanded
    summary: "Issue #380 asks to profile `lym report landed` and cut its time per call. Commit c32adf69 opens with the verb taking minutes per call, and its Root-Cause trailer names the blame of every landing as the defect. Neither it nor the change description carries a before or after figure, and no profile shows that the blame was the cost. The decision record holds no added entry that rules on this."
    fix: "This needs a figure only a build of another commit gives, so the run's parent decides between two choices. Either take the wall time of `lym report landed` on this hub with a binary built at 65dc89da113aeea791f2d5cb84b522a1b250ff46 and with one built at HEAD, and put both figures in the #380 section of _lym/landing/summary.md. Or accept the fix without figures, and the #380 section states that the time per call was not measured."
  - id: F6
    carries: F6
    severity: LOW
    class: consistency
    location: internal/driftengine/judgesnapshot.go#keptAsksDir
    summary: "keptAsksDir's doc comment says the ask machinery 'rewrites the live reports from the kept report copies' as if on every write. burlerengine's updateParentAsks calls restoreParentReports only when the live ask record is missing, as seedParentAsks does, so the reports are rewritten from the copies only then. Commit 7fd28f64's message makes the same unconditional claim."
    fix: "In internal/driftengine/judgesnapshot.go keptAsksDir's doc comment, replace the two sentences 'It reads them back into the live ask record when that record is missing.' and 'It rewrites the live reports from the kept report copies.' with one sentence: 'When the live ask record is missing, it rebuilds that record from the copies and rewrites the live reports from the kept report copies.'"
prior:
  - id: F1
    status: open
  - id: F2
    status: resolved
    answer: Every failure after ReconcileAll returns now restores only the files the applied results name and the beam file when values were renamed, and only while their bytes on disk equal what the walk left. Reinterpretation markers and template base files are written by the hub-wide step, not by reconcileWorktree, so the written set misses none of the walk's own writes. The remaining whole-snapshot restore is bounded to a failure inside ReconcileAll, which the fixer's reason covers.
  - id: F3
    status: open
  - id: F4
    status: resolved
    answer: frontDecision resolves a plain worktree to the hub through hubOfRepository, so pool, inherited-slot check, keep-warm config dirs and records dir match loadGate. treeIdentity reads the plain root, and registerRunner's doc and guard both skip a plain worktree's runner.
  - id: F5
    status: open
  - id: F6
    status: open
  - id: F7
    status: resolved
    answer: The Merge danger line now reads hub, which covers gate test resolution, report landed, drift, batten seeding and hub reconcile.
---

### [BLOCKING] Seed-Child still overwrites an operator's local override of a named module

**Location:** `internal/battenshed/seamchild.go#writeRunSettings`

**Issue:** The fix narrowed the removals to modules an earlier Call wrote, but the writes are unchanged: each module the prepared settings name gets its whole local file replaced. `internal/runprofile/template.yaml` names `loom` in every profile for every recipe, so a loom override set during run start never survives. A beam or drift override survives only while the task's `run_settings` leave that module out. The issue's expectation, that worktree creation never removes an override written after the worktree appears, therefore still fails on the common path, and the change description overstates the fix.

### [MEDIUM] A re-step still dates its changes against the first window

**Location:** `internal/driftengine/verify.go#recordGuardHalt`

**Issue:** `settleOpenSession` runs before `runJudgeSession` on every resume over a kept snapshot. A check that names changes takes `recordGuardHalt`'s default branch, which records no halt time and keeps `CheckedAt`, so `changeTime` words every later change as inside a window from `OpenedAt` to now. The reported halt texts fit this path exactly. The `resumeJudgeSession` change runs only after a clean check or a lost snapshot, both of which already restamp, so it closes nothing.

### [MEDIUM] No figures for the report landed time cut

**Location:** `internal/reportengine/landed.go#ListLanded`

**Issue:** Held by the parent in round 1, and the decision record has gained no entry that rules on it. The commits still imply that the blame removal cuts the minutes per call the issue reports, with no measurement before or after.

### [LOW] keptAsksDir's comment overstates when the live reports are rewritten

**Location:** `internal/driftengine/judgesnapshot.go#keptAsksDir`

**Issue:** `restoreParentReports` has one caller, the missing-live-record branch of `updateParentAsks`. The comment's separate sentence about rewriting the live reports reads as unconditional, which the code does not do.

## Focus departures

- "Hub reconcile restore: … is every file the walk itself wrote (configsync.ReconcileAll results, reinterpretation markers, template base files, the beam file renamed by RenameWorktreeValues) still restored?" — I judged it from the code rather than by driving it. Reinterpretation markers are written by `applyReinterpretations` in the hub-wide step and template base files by the hub-wide reconcile, not inside `reconcileWorktree`, so neither is a write of the worktree walk. I ran no gate this round. The reviewed tests were read, not run.
