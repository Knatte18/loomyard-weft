---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-scope
    location: internal/landingshed/finalize_queue.go:110
    summary: "A leader halted with HaltNoFailingRun loses its queue place: its no-outcome entry with a dead owner is pruned by the next holder, and its resume rejoins with JoinedAt now. So the Goal's first point, and the claim in doc.go, leadBatch's doc and the halt reason that each run keeps its place, do not hold for the leader."
    fix: "Keep the halted leader's place. Make the rejoin in joinQueue (finalize_queue.go:110-120) keep the JoinedAt of a standing entry of the same slug. Make the halt path keep that entry from Prune (landingqueue/queue.go:273-283), for example by recording on it, before landingHalt at finalize_batch.go:472 and :530, a state that Prune spares and the next Join clears. Unverified: which entry field can carry that state without breaking other readers of the queue record. If the parent rules that the leader may lose its place, correct the place claims instead: doc.go:122-123, the leadBatch doc at finalize_batch.go:400, the finalize_batchgate.go header line 3 and noFailingRunReason."
  - id: F2
    severity: BLOCKING
    class: scope
    origin: lens:code-scope
    location: internal/landingshed/finalize.go#runFixer
    summary: "Goal point 1 (a run holds its place until it lands or a test of its own fails) is not built for a run gating alone. When its landing gate or pre-verify fails with no failed run, such as on a farm refusal, the run still goes to its merge fixer, keepOutOfBatches gives it OutcomeFailed, and it leaves the queue's batches. The summary names this as the writer's own cut, and no entry or ruling backs it."
    fix: "In the single-run gate failure path, before runFixer and fixReview call keepOutOfBatches (finalize.go:1214 and :1298), and on the pre-verify failure that runs the fixer before the lock: when failedWithNoFailingRun(result) holds, halt with landingHalt(ctx, finalizeName, HaltNoFailingRun, ...) without setting an outcome and without spending a fixer attempt. Then drop the sentence starting 'A run landing alone whose own landing gate fails with no failed run is unchanged' from _lym/landing/summary.md. Unverified: the exact function where the lone gate's result is judged before runFixer, which the review did not read."
  - id: F3
    severity: BLOCKING
    class: scope
    origin: lens:code-scope
    location: internal/gatecli/farmattempt.go:520
    summary: "Goal point 3 (Finalize never falls back to --host local for its landing gate) is built by no change. The gate's farm attempt still falls back to tier runs on this machine, and the summary says the change leaves that placement alone. The board entry's touches list internal/gatecli, and no entry or ruling drops the point."
    fix: "Make the Finalize landing gate and batch gate wait for the farm instead of falling back to this machine: run them farm-pinned (beamsetting.GateHostFarm, which execution.farmPinned and noLocalCandidate in gatecli/farmchoice.go:309-433 already treat as having no local candidate), or have the farm attempt's fallback (farmattempt.go:520-713) refuse the local run for the finalize gate key. Remove the summary's 'This change leaves that placement alone' design decision. Unverified: how the finalize gate call (gateslot Config.GateCall, used by loomcli/roundgate.go:40) carries a host, and what a hub with no farm peers should do; if building this is out of reach, the parent must record the drop."
  - id: F4
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/landingshed/finalize_batch.go:458
    summary: "The chain reruns run back to back with no wait, so a farm outage longer than three gate calls, such as the deploy gap in the board entry's Seen, halts the leader. Each queued run then takes the lock and halts the same way in turn, and the driver re-runs each transient halt only once per visit (sheddriver/landingrerun.go). The leader does not rerun the batch gate on the farm across the outage."
    fix: "Before each rerun in the loop at finalize_batch.go:458-463, wait a named interval constant through the injectable fz.deps.Gather.Sleep(ctx, ...), as watchForJoiner does, and end the loop on its error. Add a row to TestLeadBatch_GatesTheChainAndActsOnItsVerdict that pins the waits with a fake Sleep. Unverified: whether the gate call itself already waits on a pending farm (gatecli/farmchoice.go awaitPeers) for a finalize call; if it does, name that wait in doc.go's paragraph on reruns instead."
  - id: F5
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/landingshed/finalize_batch.go:112
    summary: "Goal point 2 says a landing that moves main while runs wait never lands ahead of them. Other paths still land alone while live runs wait, and the change description names none: a landing that takes or drops a pull request (landsAtOnce, dropsBeamRecord), a failed-outcome run whose fixer change is not judged at the task head, and an othersQueued read failure."
    fix: "Two choices for the run's parent: accept these paths as exceptions to Goal point 2, recorded as a ruling, or build batching for each. The fixer adds a 'Remaining solo landings' line to _lym/landing/summary.md naming the three paths (mayLead at finalize_batch.go:112-118, decideLead at :244-249, othersQueued at finalize_queue.go:317-328) so the parent can rule."
  - id: F6
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/landingshed/finalize.go:231
    summary: "Comments in finalize.go still say a run whose pre-verify stands leads no batch: lines 231, 235, 395 and 531. The diff makes such a run lead while another live run waits, so the reason line 395 gives for skipping the gather wait is now false."
    fix: "Reword finalize.go:231 and :235 to say the run leads a batch only while another live run with no outcome waits, and otherwise lands alone on its pass. Reword :531 the same way. At :395, give a reason for skipping the gather wait that still holds: the run leads only the runs already queued."
  - id: F7
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-landing.md:20
    summary: "The PATTERN-landing background is stale on three points. Line 20 says a pre-verified run leads no batch. Late arrival (line 40) says only the first gate after each take is marked. Bisection (lines 45-50) says every failure is bisected and the culprit gets failed. The diff changes all three."
    fix: "Edit pattern/PATTERN-landing.md: at line 20, say the run leads a batch while another live run with no outcome waits. Under Late arrival, add that the reruns of a chain gate that failed with no failed run also run under the mark. Under Bisection, add that a chain or prefix gate whose call failed with no failed run is not bisected and sets no outcome: the leader reruns it up to chainGateReruns times, then halts with HaltNoFailingRun."
  - id: F8
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/landingshed/doc.go:92
    summary: "The package doc still says the leader marks only the first gate it runs after each take of its batch, which contradicts the paragraph the diff adds at doc.go:121, where reruns run under the batch's gate mark."
    fix: "Reword doc.go:92-93 so the mark covers the first gate after each take and each rerun of a chain gate that failed with no failed run."
  - id: F9
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:1960
    summary: "docs/overview.md:1960-1961 says the late-join stop holds only for the holder's first gate after each take, and that a pre-verified run leads no batch, runs no gate and lands alone. Both are stale after the diff."
    fix: "Reword docs/overview.md:1960 to include the reruns of a chain gate that failed with no failed run. Reword :1961 so the pre-verified run leads a batch while another live run with no outcome waits, and otherwise lands alone on its pass."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/landingshed/finalize_batchgate.go:59
    summary: "failedWithNoFailingRun reads any failed call whose log holds no failure report and no failing summary line as judging no code. A gate process killed mid-tier, for example by the OOM killer after a test exhausts memory, leaves such a log, so a batch whose own code caused the kill is never bisected and halts with a reason that blames the farm."
    fix: "In failedWithNoFailingRun, also require that the log shows the call ended on its own: its closing line opening with gateslot's closing-line prefix (the gate test closing line that gatecli/closing.go prints) is present. A log cut off before it answers false, so the batch is bisected. Unverified: that a refused farm call prints that closing line; if it does not, require instead that the log holds the farm refusal envelope's \"ok\":false line."
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/landingshed/handback.go:44
    summary: "The HaltNoFailingRun doc and noFailingRunReason say the gate failed with no failed run \"as did its reruns\", but bisectBatch (finalize_batch.go:530) halts with this kind after one prefix call with no reruns."
    fix: "Drop \"as did its reruns\" from the HaltNoFailingRun doc at handback.go:44, or reword it to say a chain gate halts after its reruns and a bisection prefix after one call. In noFailingRunReason (finalize_batchgate.go:84-86), drop any claim of reruns from the reason text."
---

### [BLOCKING] A halted leader loses its queue place

**Location:** `internal/landingshed/finalize_queue.go:110`, with `internal/landingqueue/queue.go:273-283` and `internal/landingshed/finalize_batch.go:472`

**Issue:** `landingHalt` ends the leader's Finalize and leaves its queue entry with no outcome and a dead owner.
The next lock holder's queue upkeep prunes the entry, and `takeBatch`, `othersQueued` and `joiningRun` already skip it because its owner is dead.
The transient re-run or `lym loom resume` joins again with `JoinedAt: time.Now().UTC()`, and `Entries` sorts by `JoinedAt`.
So the run that reached the lock first goes to the back of the queue.
Goal point 1 asks that it hold its place until it lands or a test of its own fails.
`doc.go:122-123`, the `leadBatch` doc and the halt reason all say each run of the batch keeps its place.

### [BLOCKING] A lone run's gate that fails with no failed run still costs the run its place

**Location:** `internal/landingshed/finalize.go#runFixer`

**Issue:** The change covers only the batch gate and its bisection.
A run that gates alone, under the lock or in its pre-verify, and fails with no failed run still goes to its merge fixer.
`keepOutOfBatches` (`finalize_queue.go:303-314`) gives it `OutcomeFailed`, so no later batch takes it, and its fixer spends attempts on a farm refusal.
The summary's design decisions name this as unchanged, with no record entry or ruling behind the cut.

### [BLOCKING] Goal point 3 is not built

**Location:** `internal/gatecli/farmattempt.go:520`

**Issue:** The farm attempt's fallback reads "A result with fallback set says nothing ran, so the tier can still run on this machine".
A Finalize landing gate whose farm refuses therefore still runs its tiers here, which is the full local tier2 the board entry's Seen describes.
The summary says Finalize passes no `--host` flag and that "This change leaves that placement alone".
The entry asks for the opposite outcome, and its touches include `internal/gatecli`.

### [MEDIUM] Reruns do not outlast an outage

**Location:** `internal/landingshed/finalize_batch.go:458`

**Issue:** The three gate calls run back to back.
The deploy gap in the Seen lasts until the farm's release is deployed, which can take longer than three refused calls.
Each run then leads in turn and halts the same way, and `landingRerunDue` grants each one re-run per visit before the halt goes to the operator.

### [MEDIUM] Other solo landings ahead of waiting runs are left unnamed

**Location:** `internal/landingshed/finalize_batch.go:112`

**Issue:** `mayLead` still bars a landing that takes or drops a pull request.
`decideLead` bars a failed run whose fixer change is not judged at the task head.
An `othersQueued` read failure answers false.
Each of these lands alone while live runs wait.
The change description names none of them, so the parent cannot rule on them as exceptions to Goal point 2.

### [MEDIUM] Stale pre-verify comments in finalize.go

**Location:** `internal/landingshed/finalize.go:231`

**Issue:** Lines 231, 235, 395 and 531 still say a run whose pre-verify stands leads no batch, which `mayLead`'s `(!f.preVerifyStands || f.othersWait)` now contradicts.

### [MEDIUM] Stale PATTERN-landing background

**Location:** `pattern/PATTERN-landing.md:20`

**Issue:** Lines 20, 40 and 45-50 describe the pre-verify, mark and bisection rules as they stood before the diff.

### [MEDIUM] The package doc contradicts itself on the gate mark

**Location:** `internal/landingshed/doc.go:92`

**Issue:** Lines 92-93 say the leader marks only the first gate after each take, but the new paragraph at line 121 says reruns run under the mark.

### [MEDIUM] Stale overview text

**Location:** `docs/overview.md:1960`

**Issue:** Line 1960 limits the late-join stop to the first gate after each take.
Line 1961 says a pre-verified run "leads no batch, runs no gate and lands alone".

### [LOW] A killed gate call reads as one that judged no code

**Location:** `internal/landingshed/finalize_batchgate.go:59`

**Issue:** A log cut off mid-tier holds neither a failure report nor a failing summary line, so a batch whose own test killed the gate process halts as if the farm stopped it, and no bisection runs.

### [LOW] "as did its reruns" is untrue on the bisection path

**Location:** `internal/landingshed/handback.go:44`

**Issue:** `bisectBatch` halts with `HaltNoFailingRun` after one prefix call, and that call has no reruns.

## Rejected

- The correctness lens's MEDIUM on the leader's lost queue place is the same defect as the scope lens's BLOCKING finding, so it is merged into F1 at BLOCKING.
- Merge danger: the new `no-failing-run` halt kind in the run status is a new value, not a new format. An older binary reads it as a non-transient halt and hands it to the operator, and a revert leaves nothing to undo, so the `two-way` call stands. The `landing` blast radius covers what the diff can break.
- Budget-only and unjudged chain verdicts behave as before this diff: an unjudged chain halts the row and a budget-only one gives up the batch. The diff does not change them, and the board entry's "without a test failure" points are covered by F1-F3.
- Tests: the changed tests still check what their names state. The new `GateWithNoFailedRun…` row drives `leadBatch` over a real queue store and asserts the calls, the mark, the halt kind and no outcomes. The `othersQueued` read through `leadsBatch` has no flow test, but it is not a case that broke before or guards against data loss, so no finding.
