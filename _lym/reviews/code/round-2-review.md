---
verdict: BLOCKING
prior:
  - id: F1
    status: resolved
    answer: Join (landingqueue/queue.go) now keeps a standing entry's JoinedAt, haltNoFailingRun (finalize_queue.go:319) holds the entry, and Prune spares a held entry while its pair stands. TestStore_Entries pins both. The wider loss of the batch while halted is raised as F13.
  - id: F2
    status: resolved
    answer: gateStop (finalize_batchgate.go:102) halts a lone gate with no failed run before runFixer and keepOutOfBatches, and spends no attempt. The scope-refusal and landed-during-pre-verify exceptions hold. The pre-verify halt this adds is raised as F12.
  - id: F3
    status: resolved
    answer: finalizeOnFarm pins a --gate finalize call with no --host to the farm unless beam.gate_host is local. placeRun, runFarm and rerunOnFarm bar the local fallback for it. A hub with the farm off or no peer still runs locally through farmBar's BarFarmOff and BarNoPeer. The summary describes that.
  - id: F4
    status: resolved
    answer: The rerun loop at finalize_batch.go:458 waits chainGateRerunWait through fz.deps.Gather.Sleep before each rerun. loomcli's sleepContext returns on ctx.Done, and waitToGateChainAgain ends the call on that error. The test pins both waits.
  - id: F5
    status: open
    answer: The ruling asks for a 'Remaining solo landings' line in _lym/landing/summary.md. The summary holds no such line, and grep finds no 'Remaining' in it.
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
    answer: failedWithNoFailingRun now requires the call's error envelope through output.ErrorEnvelopeLine. The killed-mid-tier row of TestFinalize_GateAndFixer pins that a log without it still goes to the fixer.
  - id: F11
    status: resolved
findings:
  - id: F12
    severity: BLOCKING
    class: design
    location: internal/landingshed/finalize_batchgate.go:102
    summary: "The F2 fix halts a pre-verify, too, when its gate fails with no failed run. preVerify (finalize_preverify.go:56) runs gateAndFix with no lock held while another run holds the parent lock, and gateStop halts that call with HaltNoFailingRun. The run's loop process then ends, so the holder's later takes skip its held entry: takeBatch at finalize_batch.go:129 drops an entry whose owner is not Live. During a farm outage, every run that reaches Finalize behind a lock holder now halts. Before, it could have waited for the lock and been gated in a batch. Goal point 1 says a run holds its place until it lands or a test of its own fails, and a pre-verify is an optional early gate whose failure judged no code."
    fix: "In gateStop (finalize_batchgate.go:102-112), split the no-failing-run case on fz.lockHeld. landedWhilePreVerifying at finalize_preverify.go:81 uses the same test to tell the lock-free pre-verify from a locked gate. Keep the halt when the lock is held. When it is not, halt nothing: call fz.gate.clearFailure() and set a new Finalize field that marks the pre-verify dropped. In gateAndFix (finalize.go:1142), return nil for that case before `passed := gateReason == \"\"`, so gate.clean, judgeFixerChange and runFixer do not run. In preVerify (finalize_preverify.go:56-71), clear the field with preVerifyOvertaken, and on it return (nil, false) without setting fz.preVerified. The run then waits for the lock unverified, and the holder's batch or its own locked gate judges it. Log the dropped pre-verify with the gate's log path. Add a row to TestFinalize_GateAndFixer for a lock-free pre-verify whose gate log holds only the refusal envelope. It asserts no halt, no fixer session and no pre-verify pass kept. Unverified: whether newFinalizeGateFixture can stand up another lock holder so preVerify runs; if it cannot, put the row in the pre-verify test that already scripts a holder."
  - id: F13
    severity: BLOCKING
    class: decision
    location: internal/landingshed/finalize_batch.go:458
    summary: "After chainGateReruns reruns, the leader halts. Its loop process ends (looplock.go's selfLockOwner names the loop process as the entry's owner). The next lock holder's takeBatch (finalize_batch.go:129) then skips the held entry because its owner is not Live. That holder gates a new chain without the halted run and lands ahead of it once the farm takes runs again. The resumed run must then merge and gate again. So the batch and its gate mark are not kept across an outage longer than the bounded waits, which Goal points 1 and 2 ask for. Several claims say each run keeps its place: summary.md:46 (the bound costs no run its place), summary.md:22, doc.go:124-125, the finalize_batchgate.go header and noFailingRunReason. They hold only for the join time."
    fix: "Two choices for the run's parent. (a) Build the Goal's way: in the rerun loop at finalize_batch.go:458, drop the chainGateReruns cap for batchGateNoFailingRun. Keep gating the same chain under the batch's gate mark, waiting chainGateRerunWait (with a backoff) through fz.deps.Gather.Sleep before each call, until a call judges code or ctx ends. Do the same for a lone gate under the lock in gateStop (finalize_batchgate.go:102). This holds the parent lock through the outage, which the summary's design decision chose to avoid. (b) Accept the bound and keep the code. The fixer then rewords the place claims to say that a halted run keeps its join time, but that a live lock holder may land ahead of it while it is halted. Those claims are _lym/landing/summary.md:22-23 and :46, internal/landingshed/doc.go:124-125, the finalize_batchgate.go header line 3, the noFailingRunReason text (each keeps its place in the landing queue) and landingqueue/doc.go (and so its place)."
  - id: F5
    carries: F5
    severity: MEDIUM
    class: consistency
    location: internal/landingshed/finalize_batch.go:227
    summary: "The F5 ruling accepted three solo-landing paths, and its fix site is _lym/landing/summary.md, which is not in this round's changes list. The ruling asks the fixer to add a 'Remaining solo landings' line naming those three paths to that file. The summary holds no such line."
    fix: "Quoting the ruling: \"The fixer adds a 'Remaining solo landings' line to _lym/landing/summary.md naming the three, and builds no batching for them.\" Add a bullet to the '## What changes' section of _lym/landing/summary.md that opens with **Remaining solo landings.** and names the three paths. They are a landing that takes or drops a pull request (mayLead with landsAtOnce and dropsBeamRecord in internal/landingshed/finalize_batch.go), a run whose fixer change this pass's pre-verify did not judge at the task head (decideLead), and a failed landing-queue read in othersQueued (internal/landingshed/finalize_queue.go). Change no code."
---

### [BLOCKING] A pre-verify with no failed run halts the run instead of letting it wait for the lock

**Location:** `internal/landingshed/finalize_batchgate.go:102`

**Issue:** `preVerify` (`finalize_preverify.go:56`) calls `gateAndFix` while another run holds the parent lock.
`gateStop` decides the no-failing-run case without asking whether the lock is held, so a pre-verify the farm refused ends in `haltNoFailingRun`.
The held entry survives Prune, but its owner, the loop process, is gone.
`takeBatch` (`finalize_batch.go:129`) skips such an entry, and so does `othersQueued`.
So the run drops out of the batches a live holder takes until the driver resumes it.
In the outage the board entry's Seen describes, every run that reaches Finalize behind a holder now halts in its pre-verify, though it could have waited for the lock and been judged in a batch.
Before the F2 fix, such a run went to its fixer.
Now it halts.
Neither keeps it in the batch.

### [BLOCKING] The bounded reruns end in a halt that gives up the batch, despite the place claims

**Location:** `internal/landingshed/finalize_batch.go:458`

**Issue:** The leader reruns the chain twice, two minutes apart, then halts with `HaltNoFailingRun` and holds its entry.
The entry keeps its `JoinedAt`, but the halted run's process has ended, so no later lock holder takes it into a batch (`finalize_batch.go:129`).
The next live run leads a smaller chain under a new gate.
If the farm is back by then, that run lands ahead of the halted one, which must merge and gate again after its resume.
That is the pattern Goal points 1 and 2 ask to end.
The summary says the bound costs no run its place, and the package doc and the halt reason say each run keeps its place.
That holds only for the queue order a resumed run rejoins at.
Whether to hold the parent lock through an outage or accept the bound is the parent's call, hence class `decision`.

### [MEDIUM] The ruled 'Remaining solo landings' line is missing from the change description

**Location:** `internal/landingshed/finalize_batch.go:227`

**Issue:** The arbiter's F5 ruling accepts the three solo-landing paths as exceptions and asks for one line in `_lym/landing/summary.md` naming them.
The summary's "A pre-verified run no longer lands ahead of waiting runs" bullet covers only the pre-verify path.
No line names the pull-request landings, the unjudged fixer change or the failed queue read.

## Not raised

The incremental rule admits only BLOCKING findings on listed files, so these go to the parent as notes:

- `internal/dobbyengine/template.yaml:15` describes `beam.gate_host` and names only the upkeep key as placing as farm whatever the setting says.
  After this diff a `--gate finalize` call with no `--host` under `auto` or `farm-first` also places as farm, and the template does not say so.
- The change description's `## Merge danger` calls the door `two-way`.
  The diff changes what `beam.gate_host: auto` and `farm-first` mean for a finalize call.
  The rubric's Merge-danger bullet counts that as a meaning change of a config setting.
