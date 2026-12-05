---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/reportflush.go#unreportedEvents
    summary: The flush's scope by the run's board parent never applies in production, because TaskView.Parent is read only for released tasks, so every started or landed run is scoped by the event's beam field alone; the test hides this by giving running tasks a Parent.
    fix: "Give the flush a board parent for every entry. In internal/dobbyengine/starts.go add a TaskView field BoardParent (doc: the worktree of the entry's nearest open parent beam on the board, the prime's name for the prime; read for every entry). In internal/battencli/dobbyreads.go DobbyTasks, set view.BoardParent for every entry from boardengine.ParentBeam(tasks, task.Slug), mapping an empty result to prime.WorktreeName, as readTaskPlacement maps an empty parent. A beam's worktree name equals its slug (hubgeom.DobbyGeometry sets slug := worktree). In reportflush.go unreportedEvents build parents from task.BoardParent instead of task.Parent, and leave TaskView.Parent and its consumers unchanged. In reportflush_test.go newReportHarness set BoardParent, not Parent, on the four entries, so the fixture holds what production fills. Unverified: whether a run whose beam project is already done should still scope to that beam; ParentBeam skips done projects, so such a run scopes to the next open beam up or the prime."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/dobbyengine/parked.go#noticeParkResumeCap
    summary: "The Delivers line asks that every run event the dobby sends carries a class and a delivery, but the parked resume-cap [dobby notice] line (a dead driver) and the gate-hold [dobby notice] line record no event with a class or delivery, while overview.md and dobbyengine/doc.go claim every run event carries one."
    fix: "In internal/dobbyengine/parked.go noticeParkResumeCap, a dead-driver run notice, first call d.batchEvent(hubevents.KindRunNotice, run.Slug, eventText(line), hubevents.ClassRunNotice) and, when it returns true, mark the cap noticed through the same updatePark call and return without posting. After a successful post, call d.recordRunEvent(hubevents.KindRunNotice, run.Slug, eventText(line), hubevents.ClassRunNotice, hubevents.DeliveryWake). In internal/dobbyengine/gatehold.go, after a successful seams.Post of gateHoldLine, call d.recordRunEvent with hubevents.KindRunNotice, ClassRunNotice and DeliveryWake. The `[run watch]` and wait-reminder lines fit no class of the decision's table, so narrow the claim instead of tagging them: in docs/overview.md change \"Every run event a dobby sends its orch carries an event class\" to name the hand-backs, chases, run notices, landing notices and lym settles. In internal/dobbyengine/doc.go change \"Every run event the dobby sends the orch carries an event class.\" the same way."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/landingshed/finalize.go:962
    summary: The two new operator-only keys are missing from unnamedBeamKeys, so Finalize's config-change notice asks the orch to re-apply a beam.orch_wake_batched or beam.report_batch_min change on the parent, which the set-triage-keys row forbids the orch at every level.
    fix: "In internal/landingshed/finalize.go configChangeNotice, append beamsetting.OrchWakeBatchedKey and beamsetting.ReportBatchMinKey to the unnamedBeamKeys literal. Extend the doc line \"beam.autonomy and the four beam.triage_ keys are never named either.\" to also name beam.orch_wake_batched and beam.report_batch_min. The file already imports beamsetting."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/dobbyengine/reportflush_test.go#TestReportFlush_LandingDelivery
    summary: "No test pins two landing-notice behaviours that guard against a lost or withheld notice: a batched landing whose append fails still posts at once, and at full with landing listed a run that ended without landing (hand-back) and a motif run's Sketch line still post at once."
    fix: "Add a failAppends bool to reportHarness, and in newReportHarness's RecordEvents return an error without appending while it is set. Add rows to TestReportFlush_LandingDelivery's table. First: both runs at full, batched \"landing\", failAppends true, wantNotices both landed lines, no mails. Second: a run that ended without landing at full with \"landing\" listed, expecting its line in wantNotices; build it like reportRunLanded with Landed false. Third: a landed motif run (Motif true) at full with \"landing\" listed, expecting its Sketch line in wantNotices. For the second and third rows give the table a field for the landed RunView builder, since landTwo builds landed non-motif runs only. Unverified: that each row fails once the guard it covers (batchEvent's false on a failed append, landNoticeClass, the Sketch skip) is broken."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-scope
    location: internal/dobbyengine/landnotice.go#rememberRuns
    summary: The diff tags a motif run's Sketch line with class landing, which the decision's table excludes from landing.
    fix: "In rememberRuns' motif case set note.Class to hubevents.ClassHandBack, a class that never batches and always wakes the orch to follow the Sketch up. Drop the LandNoticeState.Sketch field and the !note.Sketch test in settleLandNotices, since a hand-back is never batchable. Update the field doc of Class and the batched-report lines in internal/dobbyengine/doc.go, which say a Sketch line always goes at once, to say it is a hand-back."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/landnotice.go#settleLandNotices
    summary: A memory an older binary wrote holds no Class, and the wake path records it as class landing even when its run ended without landing, which the added entry says is always a hand-back.
    fix: "In settleLandNotices' wake path, drop the fallback that sets class to hubevents.ClassLanding when note.Class is empty, and pass note.Class through as it is, so a memory whose outcome this binary never decided records no class. Change the Class field's doc line \"A memory an older binary wrote holds none, and its line wakes the orch.\" to add that its event records no class."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/reportflush.go#reportFlush
    summary: When beam.yaml does not load, reportFlush returns with nothing logged, so batched events stop being reported with no sign why.
    fix: "In reportFlush split the combined check. When d.deps.LoadConfig() fails, call d.reportFailures.Fail(\"config\", \"dobbyengine: beam.yaml does not load, so no report this tick\", \"worktree\", d.geom.WorktreeName, \"error\", err) and return. On success call d.reportFailures.Recover(\"config\", ...) as deliversBatched does, then return when the interval has not passed."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-hub-events.md
    summary: The background's Never fails its verb section still says the verb goes on as if the append had succeeded, but the diff returns the append's error and the dobby acts on it by posting a batched event's line at once.
    fix: "In pattern/PATTERN-hub-events.md, section \"Never fails its verb\", add one line after \"The verb that made the event goes on as if the append had succeeded.\": the append also returns its error, and a caller may act on it without failing, as the dobby posts a batched event's line at once when its append failed."
  - id: F9
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The Merge danger section's blast radius names dobby, but the diff also changes hubevents.Recorder.Append, which every verb's event recording goes through, and the settlement table the orch's autonomy text renders."
    fix: "In _lym/landing/summary.md, section ## Merge danger, change the line **Blast radius:** dobby to **Blast radius:** hub."
---

### [MEDIUM] The flush's board-parent scope never applies in production

**Location:** `internal/dobbyengine/reportflush.go#unreportedEvents`
**Issue:** D1 scopes the flush to runs whose parent beam is the dobby's worktree, looked up on the board by the event's slug, with the event's `beam` field only as the fallback.
`unreportedEvents` builds its parent map from `TaskView.Parent`.
`battencli.DobbyTasks` fills that field only for released tasks (`internal/battencli/dobbyreads.go:717-723`), and its doc says "read for released tasks" (`internal/dobbyengine/starts.go:45`).
So every running or landed run maps to `""`, and `reportScoped` decides by `Beam` alone.
`reportflush_test.go:87-89` gives running tasks a `Parent`, so the test passes on a path the real dobby never takes.
The change description's scope claim rests on the same path.
Today's events come from the run's own parent dobby, so `Beam` gives the same answer.
A `lym-settle` event a later site records with another beam would go to the wrong dobby.

### [MEDIUM] Two `[dobby notice]` run events carry no class or delivery

**Location:** `internal/dobbyengine/parked.go#noticeParkResumeCap`
**Issue:** The Goal's Delivers line reads "Every run event the dobby sends carries a class and a delivery", and D1's run-notice row is a `[dobby notice]` line about a dead driver.
`noticeParkResumeCap` posts a dead-driver `[dobby notice]` line (`parked.go:188-194`), and `gatehold.go:117` posts a gate-hold `[dobby notice]` line.
Neither records an event with a class or delivery, and neither is batchable under `beam.orch_wake_batched`.
`docs/overview.md` and `internal/dobbyengine/doc.go` now claim that every run event the dobby sends carries a class.

### [MEDIUM] Finalize's config-change notice names the two new operator-only keys

**Location:** `internal/landingshed/finalize.go:962`
**Issue:** `unnamedBeamKeys` leaves out `beam.autonomy` and the four triage keys, because the `set-triage-keys` row keeps them from the orch (`finalize.go:935-936`).
The diff puts `beam.orch_wake_batched` and `beam.report_batch_min` under that row, but the list does not include them.
A task branch that changes either key therefore gets a notice asking the orch to re-apply it on the parent.

### [MEDIUM] No test pins the batched landing's fallbacks

**Location:** `internal/dobbyengine/reportflush_test.go#TestReportFlush_LandingDelivery`
**Issue:** Each report test uses a recorder that succeeds (`reportflush_test.go:59-64`), and each runs only landed, non-motif runs.
Nothing fails if a failed batched append drops the landing notice instead of posting it (`landnotice.go:185-189`).
The same holds if an unlanded run's hand-back line or a Sketch line gets batched at full.
`landnotice_test.go`'s unlanded and motif rows wire no `Report` seam, so batching never applies there.

### [LOW] A Sketch line is tagged class `landing`

**Location:** `internal/dobbyengine/landnotice.go#rememberRuns`
**Issue:** D1's table defines `landing` as "the landing notice of a run that landed, bar a motif run's Sketch line".
The diff gives the Sketch line `hubevents.ClassLanding` and adds a `Sketch` flag to keep it from batching.
The event record therefore carries a class the table rules out for that line.

### [LOW] An older memory's unlanded line is recorded as `landing`

**Location:** `internal/dobbyengine/landnotice.go#settleLandNotices`
**Issue:** A memory an older binary wrote has an empty `Class`, and the wake path falls back to `ClassLanding` (`landnotice.go:196-200`).
That includes a run that ended without landing, which the added entry of 2026-12-05 says is a hand-back and never class `landing`.

### [LOW] A beam.yaml that fails to load stops the flush silently

**Location:** `internal/dobbyengine/reportflush.go#reportFlush`
**Issue:** `if err != nil || now.Sub(mark.Flushed) < ...` returns on a load error without logging and without opening an episode.
Every other failure in the flush goes through `d.reportFailures`, so this one leaves no trace while batched events pile up.

### [LOW] PATTERN-hub-events' background contradicts the new append contract

**Location:** `pattern/PATTERN-hub-events.md`
**Issue:** The "Never fails its verb" section says the verb goes on as if the append had succeeded.
The diff makes `Recorder.Append` return its error and has the dobby post a batched event's line when its append failed.
`internal/hubevents/doc.go` was updated to match, but the rule's background was not.

### [LOW] The blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md`
**Issue:** `hubevents.Recorder.Append` and `boardengine.RecordEvents` carry every verb's event recording, and the diff changes their contract.
The settlement table also renders into the orch's `role-autonomy.md` and the overview's autonomy block.
A fault in either reaches beyond the dobby.

## Rejected

- code-correctness F4: a failed `dropLandNotice` after a batched append records the landing twice. The wake path makes the same trade, re-posting a line whose memory write failed. The state write is one `UpdateState` call, and a second report line costs no data. This is not a defect the batch path adds.
- code-tests LOW, the harness gives running tasks a `Parent`: folded into F1, whose fix moves the fixture onto the field production fills.
- code-scope F1 and the code-tests scope note: duplicates of F1, kept under the correctness lens's origin.
