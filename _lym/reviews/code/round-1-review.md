---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/landingshed/finalize_gather.go:51
    summary: The deferred batch-wait record runs on every return after start, so under the real clock every Finalize that enters gatherBatch records a landing_batch wait even when the first poll ends it without waiting; the test passes only on its frozen fake clock.
    fix: "In gatherBatch, move the declaration `var waitedFor []string` above the defer, and change the defer to `defer func() { if waitedFor != nil { fz.recordWait(landingwait.KindBatch, start, gather.Now()) } }()`, so only a wait that slept at least once is recorded (waitedFor is set just before each Sleep at finalize_gather.go:100). In TestGatherBatch (internal/landingshed/finalize_gather_test.go), add a `nowStep time.Duration` field whose value the fake `Now` adds to `now` on each call, and add a row such as `{name: \"NoRecordWhenNothingIsDueUnderAMovingClock\", batchMax: 3, waitMin: 10, runs: []GatherRun{timing, atCode}, nowStep: time.Second}`; for a row with nowStep set, skip the waited-length assertion and keep the existing no-record assertion. Unverified: that this new row fails against the current code; it should, since start and the deferred Now then differ by at least one step."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/reportengine/timing_test.go:1190
    summary: No test gives a pair records branch a landing wait record, so the readLandingWaits call in selectPairRuns (timing.go:334), which reads the record at a finished or in-flight run's branch tip, could be deleted with every test still passing.
    fix: "In the TestComputeTiming row \"a pair branch whose shed state is done is finished…\", pass as the last argument of the `donelive` pairBranch call a map holding a landing wait record at `path.Join(filepath.ToSlash(loomengine.LoomDurableDirRel()), landingwait.FileName)`, built with json.Marshal as the landed-run row does, holding one landingwait.KindParentLock wait from secondsAfter(start, 1250) to secondsAfter(start, 1310). In its check, assert with wantWaits that `donelive` has WaitParentLock 60 and `donegone` has none. Unverified: that wantWaits accepts a map holding one kind and treats the others as zero; read the helper in timing_test.go before relying on it."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/landingshed/finalize_gather_test.go:185
    summary: No TestGatherBatch row has a running candidate with an empty LastReviewRow, so the rule that a run whose recipe has no review row is waited for at every row, which keeps pawl runs in the batch, is unpinned.
    fix: "In TestGatherBatch, add a row whose candidate is `atDescribe(\"sib\", \"main\", true)` with `LastReviewRow` set to \"\" (build it as a local copy like `overdue` is built), with joinsAt 5 * time.Minute and the same wantWaited as WaitsUntilDueRunJoins, 5*time.Minute + 5*time.Second."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/reportengine/timing_test.go:1211
    summary: No report test feeds a landing wait record that does not decode, so the finding readLandingWaits raises for it (timingwaits.go:342-345) is uncovered.
    fix: "Add a TestComputeTiming row with a landed run (landedRunWith) whose extra files hold `{` at `path.Join(filepath.ToSlash(loomengine.LoomDurableDirRel()), landingwait.FileName)`, and assert with wantFindings one finding on that run's tag whose text holds \"decode the landing wait record\", and that the run's landing wait kinds are all zero."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/landingshed/parentguard_test.go:455
    summary: No test checks the stretch the guard reports when the lock wait ends without the lock, on a pause, cancellation or failed sleep, though ensure closes the last stretch on that path (parentguard.go:101).
    fix: "In TestParentGuard_EnsureTakesFreeLockAndWaitsBehindAnother, add a subtest that holds the lock with guardOwnerOther, sets g.sleep to return errors.New(\"stop\") on its first call, collects onWaitEnd stretches as the existing subtest does, calls g.ensure, and asserts ensure returns an error and exactly one stretch of kind landingwait.KindParentLock whose end is not before its start."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/landingshed/config.go:83
    summary: The BatchWaitMin field doc still describes the batch wait as waiting for any run at Finalize or estimated to reach it, without the new rule that only a run past its recipe's last review row is waited for, which every other description of landing.batch_wait_min gained in this diff.
    fix: "After the line at internal/landingshed/config.go:83, add the comment line `// Only a run past its recipe's last review row is waited for, whatever its estimate.`"
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/reportengine/seam_enforcement_test.go:34
    summary: Commit 45f8bc345 widens reportengine's import allowlist with internal/landingwait, a limit in a test that exists at the review base, and no Loosened-Check trailer names it; the one trailer, on a79d988d8, names only landingshed's files.
    fix: "Add a commit in the range whose message carries the trailer `Loosened-Check: TestToldGeometryInvariant_AllowlistOnly in internal/reportengine — admits the import internal/landingwait — the test rejected that import in timingwaits.go, runs.go and timing_test.go`, naming the files that import it."
---

### [MEDIUM] The batch-wait record counts waits that never waited

**Location:** internal/landingshed/finalize_gather.go:51

**Issue:** `defer func() { fz.recordWait(landingwait.KindBatch, start, gather.Now()) }()` runs on every return after `start`.
The production clock is `time.Now` (`internal/loomcli/landingdeps.go:392`), and `recordWait` drops a wait only when `!to.After(from)` (`finalize.go:854`).
A first poll that finds no run due, the own entry gone, a full batch or a pause therefore still appends a `landing_batch` wait.
Its length is however long the queue and `Gather.Runs` reads took.
Every Finalize then writes the tracked record, and a read crossing a second boundary shows in `lym report timing` as batch-wait seconds.
This contradicts the focus's "batch kind kept clear of waits that never waited", `TestGatherBatch`'s own doc ("a wait that did not leaves no record") and the change description.
The test's rows with `wantWaited == 0` pass only because the fake `Now` stands still until the first `Sleep`.

### [MEDIUM] The landing wait read at a pair branch's tip is untested

**Location:** internal/reportengine/timing_test.go:1190

**Issue:** `selectPairRuns` reads each finished or in-flight run's landing wait record at its branch tip (`timing.go:334`).
The board entry's study case, a finished run whose worktree still stands, is exactly this path.
Only the landed-run row (`timing_test.go:1211`) carries a record.
The finished-run row passes `nil` extra files, so removing that read fails no test.

### [LOW] A recipe with no review row is not pinned as waited for

**Location:** internal/landingshed/finalize_gather_test.go:185

**Issue:** `pastLastReview` reads an empty `LastReviewRow` as index -1, so every known row is past it, and pawl runs stay in the batch.
Every running fixture in `TestGatherBatch` sets `LastReviewRow: "Review"`, so a regression that skips such runs would pass.

### [LOW] An undecodable landing wait record in the report is untested

**Location:** internal/reportengine/timing_test.go:1211

**Issue:** `readLandingWaits` turns a record that does not decode into a finding (`timingwaits.go:342-345`), as `reportengine/doc.go` states.
`TestParse/NotJSONIsAnError` covers the parser alone, and no `TestComputeTiming` row writes a malformed record.

### [LOW] The guard's last stretch on a failed lock wait is untested

**Location:** internal/landingshed/parentguard_test.go:455

**Issue:** `ensure` calls `endStretch(ended)` whether or not the acquire succeeded.
The only `onWaitEnd` test drives the granted path, so a change that records nothing on a pause or cancellation would pass.

### [LOW] The BatchWaitMin field doc misses the last-review-row rule

**Location:** internal/landingshed/config.go:83

**Issue:** The field doc reads "It waits for the other runs on its parent at Finalize or estimated to reach it within those minutes."
`template.yaml`, `PATTERN-landing.md`, `doc.go`, `docs/overview.md`, the orch role contract and the recipe comments all gained the rule that only a run past its recipe's last review row is waited for.
This doc did not.

### [LOW] reportengine's allowlist widening has no Loosened-Check trailer

**Location:** internal/reportengine/seam_enforcement_test.go:34

**Issue:** The rubric makes a limit widened in a test that exists at the review base a finding, unless a `Loosened-Check:` trailer names it with a measured cause.
The trailer on a79d988d8 names `TestToldGeometryInvariant_AllowlistOnly`.
Its cause names only landingshed's `finalize.go`, `finalize_gather.go` and `parentguard.go`, so reportengine's test of the same name is widened with no trailer.

## Rejected

- code-correctness NIT on `selectPairRuns` (`timing.go:275-283`): a repository read failure on a branch with no live pair now fails the report instead of leaving the branch out unread. That failure is a broken repository, the same class of error that already aborts the report for a live branch, and the board entry's ask to read a done branch's state whether or not its pair stands requires reading the branch. This is not a defect.
- code-tests finding 4, that the no-record assertion holds only on the frozen fake clock: this is the same defect as F1, merged into it, and F1's fix adds the moving-clock row.
