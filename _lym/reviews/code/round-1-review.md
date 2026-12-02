---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/landingshed/prsession.go:77
    summary: "The PR-Review and sampler session resumes set ResumeSessionID but no ResumeRunDir, so under auto the transcript carry and Prepare each pick anew and the resume can land on an account that does not hold the transcript"
    fix: "Make both resumes name the run directory their session last ran in. In internal/landingshed/prsession.go (ensureSession, beside `spec.ResumeSessionID = rec.SessionID`) and internal/loomshed/samplersession.go:217 (same line in samplerRun.ensureSession), set `spec.ResumeRunDir` to the run directory of the session's previous launch. Record that directory when the session starts, as a new field of pullrequest.Record and samplerengine.Record written beside StrandGUID/SessionID in the existing updateRecord / samplerengine.UpdateRecord calls. Unverified: whether shuttleengine's StartSession result already exposes the launch's run directory (not read); if it does not, add it to that result where the run directory is created. With ResumeRunDir set, CarryTranscript, CheckResume and Prepare all read the same account.json, as the relaunch and crash-resume paths in this diff already do."
  - id: F2
    severity: BLOCKING
    class: design
    origin: handler
    location: docs/overview.md:530
    summary: "PATTERN-config-key-names: the account passage names the pacing keys as bare `target`, `rate_span`, `minimum_active_time`, `fallback_cap`, `horizon` and `weights` instead of in full"
    fix: "In docs/overview.md's account passage, replace the two lines \"`claude.pacing` tunes the forecast through its keys\" / \"`target`, `rate_span`, `minimum_active_time`, `fallback_cap`, `horizon` and `weights`.\" with full key names, for example: \"The forecast is tuned by `claude.pacing.target`, `claude.pacing.rate_span`, `claude.pacing.minimum_active_time`,\" / \"`claude.pacing.fallback_cap`, `claude.pacing.horizon` and `claude.pacing.weights`.\" These keys exist under `pacing:` in internal/shuttleengine/claudeengine/template.yaml."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/battencli/accountpick.go#AdmitTaskStart
    summary: "Dobby reserves with an empty kind and model (`keeper.ReserveAccount(\"\", \"\")`), while D10 asks that the reservation record the kind and model of the run's first row and that the admission rate the session by them; no added entry records the departure"
    fix: "In AdmitTaskStart, pass the run's first row's session kind (its row name, as claudeengine's sessionKind records a run's row) and its model key to keeper.ReserveAccount instead of \"\" and \"\". Obtain them from the task's recipe through the dobby seam: extend Deps.AdmitStart's caller in beamcli/dobbydeps.go to hand AdmitTaskStart the first row's name and model-spec. Unverified: which shedrecipe or dobby reader resolves a task's first row and its model before the run starts (not read). If none does without starting the run, leave the code and raise the departure with the run's parent instead; the summary.md design-decision line alone does not amend D10."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/claudeengine/accountverbs.go:95
    summary: "The account view and many docs and help texts still describe 'the account a new auto worktree takes/gets', though creation no longer picks and auto picks per fresh session"
    fix: "Reword each to the account a fresh auto session would take now, as docs/overview.md already does in this diff: internal/shuttleengine/claudeengine/accountverbs.go:95 and the printed strings near lines 151 and 263 (update the expectations in accountverbs_test.go near lines 353, 394 and 420 to match), claudeengine/doc.go near lines 156 and 170, shuttleengine/accountkeeper.go near lines 42 and 180, claudecli/cli.go:194, battencli/overview.go:692, battencli/overviewaccounts.go:27, boardengine/doc.go:196, boardengine/beammodes.go:259, 340 and 404, hubgeom/beammodes.go:323 and beamcli/doc.go:220."
  - id: F5
    severity: MEDIUM
    class: scope
    origin: lens:code-tests
    location: internal/shuttleengine/claudeengine/accountreserve_test.go#TestClaude_ReserveAccount
    summary: "No test pins that two admissions that interleave on one account admit no more than the forecast allows; the only cross-worktree case runs the two ReserveAccount calls one after the other"
    fix: "Add a subtest to TestClaude_ReserveAccount on the `pacing:\\n  fallback_cap: 1\\n` engine with only account 1 registered (as ASecondWorktreesReservationCountsTheFirstInItsForecast builds it), running the two engines' ReserveAccount concurrently from two goroutines joined by a sync.WaitGroup, and assert exactly one result is Admitted and the ledger holds one reservation. Unverified: that the test fails once the judgment is moved outside updateCacheRecord's hold."
  - id: F6
    severity: MEDIUM
    class: scope
    origin: lens:code-tests
    location: internal/shuttleengine/claudeengine/accountreserve_test.go#TestPrepare_TakesTheWorktreesReservation
    summary: "No test pins that a taken reservation is never taken again by a later fresh launch or by a resume, a break that gives two launches one --launch id and merges their ledger entries"
    fix: "In TestPrepare_TakesTheWorktreesReservation's open-reservation row, after the first Prepare, run a second fresh Prepare and a resume Prepare (Spec.ResumeSessionID set to a valid session id) in new run directories, and assert each settings.json's status line holds `--launch '<its own session id>'` and not the reservation id."
  - id: F7
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "Merge danger calls the door two-way and the blast radius accounts, but the diff changes the machine-wide session ledger's reservation format (hub, worktree, taken) that other hubs' lym binaries on the machine read, changes what `beam.account: auto` means (a pick per fresh session instead of one per worktree), and gates every dobby task start and every session resume"
    fix: "In _lym/landing/summary.md's `## Merge danger` section set `**Door:** one-way` and `**Blast radius:** runs`."
  - id: F8
    severity: LOW
    class: consistency
    origin: handler
    location: internal/shuttleengine/claudeengine/doc.go:117
    summary: "claudeengine's doc says only a launch, a fresh-resolving resume, SetAccount and the usage-limit switch run a pick and 'No other call does', but ReserveAccount also runs a pick and appends its record to the session ledger"
    fix: "In internal/shuttleengine/claudeengine/doc.go, in the sentence \"A launch, a resume that resolves its account afresh, SetAccount and the usage-limit switch write a row or run a pick.\" add ReserveAccount as a call that runs a pick and records it in the session ledger without writing a row, so the following \"No other call does\" holds."
  - id: F9
    severity: LOW
    class: consistency
    origin: handler
    location: docs/overview.md:536
    summary: "The overview says a usage-limited auto session switches to another account that admits it, but SwitchAccount takes the first unblocked logged-in candidate of the order, which need not admit the session"
    fix: "In docs/overview.md replace \"Under `auto`, a session that meets a usage limit switches to another account that admits it.\" with \"Under `auto`, a session that meets a usage limit switches to the first other unblocked, logged-in account of the forecast order, and waits for the reset when there is none.\""
  - id: F10
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: internal/shuttleengine/claudeengine/sessionledger.go#recordLaunch
    summary: "D10 says the launch's first status line call removes the reservation; the code removes it only at the first call that carries activity, a departure summary.md names as a design decision with no added entry"
    fix: "Two choices for the run's parent: accept the departure (a taken reservation is renewed at the take and is not double-counted while the launch's ledger entry has no activity), or have recordLaunch delete `ledger.Reservations[launch]` on every stamp, not only when entry.LastActivity is set."
  - id: F11
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/accountswitch.go#SwitchAccount
    summary: "SwitchAccount rewrites the run's account.json before it updates the row; when the account-file update fails it returns an error with the run record already moved while the session still runs on the limited account"
    fix: "In SwitchAccount, move the `writeLaunchedAccount(runDir, moved)` call after the successful updateAccountFile call, so a failed row write leaves the run record on the launched account."
  - id: F12
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/accountenv.go#resolveLaunchAccount
    summary: "A reservation marked taken is left unreleased when accountLaunch fails after the take, so it counts against the reserved account's forecast until it lapses"
    fix: "In resolveLaunchAccount, after the final `c.accountLaunch(row.number())` call, release the taken reservation when that call returns an error: join `c.releaseReservation(reservationID)` into the returned error when reservationID is not empty, as the settleRow error path already does."
  - id: F13
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/starts.go#admitStart
    summary: "A task's AccountWait is cleared only by a later admission, so a task refused once and then held by another hold keeps a stale wait the view shows as 'waits on account room' in place of its real hold"
    fix: "In startReady, clear the start record's AccountWait through d.updateStart whenever a task with a recorded AccountWait does not reach d.admitStart on this tick (it is held by beam.max_runs, the plan-ahead bound, a backoff, the task limit or the hub cap), or in BuildView show AccountWait only while no other hold of the task applies."
  - id: F14
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/dobbyengine/starts_test.go:493
    summary: "The first subtest of TestStartReady_AccountAdmission asserts BuildView's not-ready AccountWait, which TestBuildView's ATaskWaitingForAccountRoomIsNotReadyAndTakesNoSlot row and its Ready() check already cover"
    fix: "Drop the BuildView block (the `view := BuildView(...)` call and its two assertions) from the first subtest of TestStartReady_AccountAdmission in internal/dobbyengine/starts_test.go, keeping the start record's AccountWait assertion."
  - id: F15
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/starts.go#admitStart
    summary: "With no window reading the forecast text is empty and the hold log line ends in an empty `()`"
    fix: "In admitStart, append ` (<forecast>)` to the hold line only when wait.Forecast is not empty."
---

### [BLOCKING] PR-Review and sampler resumes lose their account under auto

**Location:** internal/landingshed/prsession.go:77 (and internal/loomshed/samplersession.go:217)

**Issue:** Both ensureSession paths start a resume with only `ResumeSessionID`.
With no run directory, `resumeConfigDir("")` decides through `launchConfigDir`, which under `auto` now picks anew with an empty session, and the transcript is carried there.
Prepare then resolves again through `resolveLaunchAccount`/`settleRow` with the session's own kind and model, and the forecast order can differ, so the session may start on an account that does not hold the transcript.
Before this diff an auto row kept its account, so these resumes were stable; D9 asks that a resume stay on the account its run recorded.

### [BLOCKING] Pacing keys named short in docs/overview.md

**Location:** docs/overview.md:530

**Issue:** PATTERN-config-key-names requires a config key named in a doc to be written in full, `<module>.<dotted path>`.
The new account passage names `claude.pacing` and then the bare `target`, `rate_span`, `minimum_active_time`, `fallback_cap`, `horizon` and `weights`.

### [MEDIUM] Dobby's reservation carries no kind or model

**Location:** internal/battencli/accountpick.go#AdmitTaskStart

**Issue:** D10: "The reservation records its own id, its account, and the kind and model of the run's first row, by which D8 rates it."
The diff calls `ReserveAccount("", "")`, so the admission is judged on the account's whole rate.
summary.md lists this as a design decision, but no `Added after Discussion` entry amends D10.

### [MEDIUM] Stale "new auto worktree" wording across the account view, help and docs

**Location:** internal/shuttleengine/claudeengine/accountverbs.go:95

**Issue:** Creation no longer picks, and `auto` picks per fresh session.
The account view's printed line, its doc and many help and package docs still name the account "a new auto worktree takes/gets".
The diff updated only docs/overview.md.

### [MEDIUM] No test of interleaved admissions

**Location:** internal/shuttleengine/claudeengine/accountreserve_test.go#TestClaude_ReserveAccount

**Issue:** The record's acceptance names "two admissions on one account that interleave admit no more than the forecast allows".
The one cross-worktree case runs sequentially, so it would pass even if the judgment left the lock hold.

### [MEDIUM] No test that a taken reservation is never taken again

**Location:** internal/shuttleengine/claudeengine/accountreserve_test.go#TestPrepare_TakesTheWorktreesReservation

**Issue:** The `Taken` skip and `mayTakeReservation: !resume` are unpinned.
A break would give two launches one `--launch` id and merge their ledger entries.

### [MEDIUM] Merge danger understated

**Location:** _lym/landing/summary.md

**Issue:** The rubric makes a `two-way` call a finding when the diff changes a record another binary reads or changes what a setting means.
The session ledger is machine-wide and read by every hub's lym on the machine, and the diff adds `hub`, `worktree` and `taken` to its reservations.
`beam.account: auto` changes from one pick per worktree to one per fresh session.
The blast radius "accounts" names less than the diff can break: every dobby start now passes through the admission, and every resume through the run-directory account lookup.

### [LOW] claudeengine doc omits ReserveAccount's pick

**Location:** internal/shuttleengine/claudeengine/doc.go:117

**Issue:** The doc lists the calls that write a row or run a pick and then says "No other call does".
ReserveAccount runs the order and appends a pick record.

### [LOW] Overview overstates the usage-limit switch

**Location:** docs/overview.md:536

**Issue:** SwitchAccount takes the first unblocked logged-in candidate other than the limited one, admitting or not, and the overview claims it takes one that admits the session.

### [LOW] Reservation removed at first activity, not first call

**Location:** internal/shuttleengine/claudeengine/sessionledger.go#recordLaunch

**Issue:** D10 says the first status line call removes the reservation.
recordLaunch deletes it only once the stamp carries activity.
summary.md presents this as a design decision without an added entry, so the parent rules on it.

### [LOW] Run record moved before the row write in SwitchAccount

**Location:** internal/shuttleengine/claudeengine/accountswitch.go#SwitchAccount

**Issue:** A failed account-file update leaves account.json naming the new account while the session runs on the limited one.
The next limit then blocks the wrong account.

### [LOW] Taken reservation leaks on a failed launch

**Location:** internal/shuttleengine/claudeengine/accountenv.go#resolveLaunchAccount

**Issue:** Only the settleRow error path releases a taken reservation.
An accountLaunch failure leaves a phantom reservation counted until it lapses.

### [LOW] Stale AccountWait misreports a task's hold

**Location:** internal/dobbyengine/starts.go#admitStart

**Issue:** The wait clears only on a later admission.
A task then held by max_runs, a backoff or another hold still shows "waits on account room", and BuildView skips its AtMaxRuns/AtPlanAheadMax accounting.

### [LOW] Duplicated view assertion in the starts test

**Location:** internal/dobbyengine/starts_test.go:493

**Issue:** The BuildView block repeats coverage that the new TestBuildView row already holds.

### [NIT] Empty forecast parentheses in the hold log line

**Location:** internal/dobbyengine/starts.go#admitStart

**Issue:** `hold start a: waiting for account room on A [1] ()` when no window has a reading.

## Rejected

- Pick order is a weighted forecast, not D9's lexicographic seven_day-reset-first order: not this diff's subject. The Goal's "Takes:" line names account-forecast's candidate order as an input this part takes, and the diff leaves `orderCandidates` unchanged.
- claudeengine/doc.go still names `default`: every remaining mention describes the legacy value that D9's resume and the tolerant row reads must still handle, not a setting the doc offers.
