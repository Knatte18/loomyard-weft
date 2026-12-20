```yaml
lens: code-correctness
outcome: reported
```

**Lens: code-correctness. I ran each changed function and branch on concrete inputs and checked the result.**

**Function and branch list**
- `judgeBatchGate`:
  - With an empty reason it returns Passed.
  - With `RunnerCrash` and `noFailingRun=true` it returns Unjudged, because the unjudged case comes first.
  - With `BudgetFindings` and no other failures it returns BudgetOnly.
  - With reason "failed" and `noFailingRun=true` it returns NoFailingRun.
  - With `TimedOut` set, `failedWithNoFailingRun` answers false, so the verdict is Blames.
  - Correct.
- `failedWithNoFailingRun`:
  - A passed or zero result (`Status` != Failed, including the zero result `gateChainCommit` returns with a non-nil end) gives false.
  - An empty `Log` gives false.
  - An unreadable log gives false and a warning.
  - A log holding only the refusal envelope gives true.
  - A log where tier0 exited 0 and the later tiers were refused gives true.
  - A log with a nonzero tier or build summary line gives false.
  - A killed or partial log (the lym gate process OOM-killed or SIGKILLed mid-tier, so no summary line and no report) gives true. That last case is a finding, below.
- `leadBatch` rerun loop:
  - First call NoFailingRun, rerun 1 NoFailingRun, rerun 2 NoFailingRun: three calls, then `HaltNoFailingRun`. Correct.
  - A rerun that a joiner stops: `gateChainCommit` returns reason "", so the verdict becomes Passed. The loop exits on `joined`, and the `fz.join.joined` check before the switch returns false. Correct.
  - A rerun that turns into Blames: `result` and `chainFailures` are the rerun's, and bisection uses them. Correct.
  - A rerun that ends with an `end`: the loop exits and returns `end`. Correct.
  - On a rebuild iteration (`continue` after a bisection), `join.watch` is nil, so the first gate has no mark and only the reruns are marked. Harmless.
- `leadBatch` NoFailingRun halt: settled is true, with a halt ending. No outcome is set and the gate mark is removed by the defer in `gateWatched`. The leader's own queue place is lost; finding below.
- `bisectBatch` NoFailingRun case: prefix 1 fails with no failed run, so it halts with no outcome and no reruns. This matches the bisectBatch doc. The halt kind's doc says "as did its reruns", which is untrue on this path; finding below.
- `leadFacts.mayLead`:
  - `preVerifyStands=true, othersWait=false` gives false.
  - `true, true` gives true.
  - `preVerifyStands=false` gives true, as before.
  - Correct.
- `leadsBatch`: `othersQueued` is read only when the pre-verify stands. Correct.
- `othersQueued`:
  - A queue read error gives false and a warning, so the run lands alone.
  - Only its own entry gives false.
  - A live other entry with no outcome gives true.
  - A live other entry whose seams cannot be built or which does not stand also gives true. Then `takeBatch` returns 1 member, `leadQueued` returns false, and the run falls through to `checkGate`. `checkGate` reuses the pre-verify when the head and the merge are up to date (`finalize_preverify.go:194`). Correct.
- `HaltKind.Transient` with `HaltNoFailingRun` gives true, and `landingRerunDue` re-runs it once per visit. Correct.
- `noFailingRunReason`: correct wording, with slugs and log.

**Findings**

1. **MEDIUM · design** · `internal/landingshed/finalize_batch.go:472` with `internal/landingshed/finalize_queue.go:110`
   - The leader halted with `HaltNoFailingRun` does not keep its queue place, though the comments at `finalize_batch.go:400` and `doc.go:122-123` and the halt reason claim each run of the batch does.
   - The leader's entry keeps no outcome. Once its process ends, the next lock holder's upkeep `Prune` removes it, since it has no outcome and no live owner (`landingqueue/queue.go:273-283`).
   - Either way, the transient re-run or `lym loom resume` reaches `joinQueue` (`finalize.go:384`). That writes a fresh entry with `JoinedAt: time.Now().UTC()` (`finalize_queue.go:119`), and `Entries` sorts by `JoinedAt`, so the leader rejoins at the back.
   - The waiting members keep their places; the leader, the run that reached the lock first, does not.

2. **LOW · design** · `internal/landingshed/finalize_batchgate.go:59`
   - `failedWithNoFailingRun` classes any failed call whose log lacks a failure report and a failing summary line as judging no code.
   - A run's own code can produce that log: for example, a test that exhausts memory until the OOM killer takes the lym gate process, or one that kills the process group. The log then stops mid-tier with neither line.
   - Such a batch is never bisected. It halts transient with a reason blaming the farm, is re-run once, and halts again for the operator, so no run is blamed.
   - The evidence is the log shape `FailedTier` and the header check read (`gateslot/runlog.go:944-963`); the gate prints the report only at its close (`gatecli/run.go:662`).

3. **LOW · consistency** · `internal/landingshed/handback.go:44` and `internal/landingshed/finalize_batchgate.go:84`
   - `HaltNoFailingRun` and `noFailingRunReason` both say the gate failed with no failed run "as did its reruns".
   - The `bisectBatch` path (`finalize_batch.go:530`) halts with this kind on one prefix call and no reruns, so the doc is wrong for that path.

**Tool calls**
1. `finalize_queue.go:60-94`, `preVerified` users and failure-report print sites: to confirm `joinQueue`'s entry point and whether `checkGate` reuses a standing pre-verify. My context lacked both.
2. `joinQueue` caller, the `printFailureReport` call site and `finalize_preverify.go:186-200`: to confirm that rejoining runs each Finalize call and where the report is printed.

I created no throwaway repository.
