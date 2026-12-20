```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Map the diff's changes to the board entry's Goal points and report scope gaps.

**Decisions** (the decision record has no `Added after Discussion` entries)
- G1: a run holds its place in the landing queue until it lands or a test of its own fails. A batch gate that ends without a test failure keeps the batch and its gate mark, and the leader reruns the same batch gate on the farm, with no rebase and no new gate per run.
- G2: a landing that moves `main` while runs wait takes the waiting runs into its batch and never lands ahead of them.
- G3: Finalize never falls back to `--host local` for its landing gate.

**Changes → decision**
- C1, the new no-failing-run verdict: `finalize_batchgate.go` (`batchGateNoFailingRun`, `failedWithNoFailingRun`, `chainGateReruns`, `judgeBatchGate` moved and extended, `chainSlugs`, `noFailingRunReason`) → G1.
- C2, the chain rerun loop and halt in `leadBatch`, plus the halt in `bisectBatch` (`finalize_batch.go:454-472`, `:526-530`) → G1.
- C3, the `HaltNoFailingRun` kind and its `Transient` entry (`handback.go`) → G1. The C2 halt forces it.
- C4, a standing pre-verify leads while others wait: `leadFacts.othersWait`, `mayLead`, `leadsBatch`, `othersQueued`, the `preVerifiedStands` log text → G2.
- C5, `doc.go` and doc-comment rewording → forced by C1–C4.
- C6, test changes in `finalize_batch_test.go`, `finalize_queue_test.go` and `handback_test.go` → forced by C1–C4.
- No change traces to no decision, and no commit carries a `Pattern-Departure:` trailer.

**Decision → changes**
- G1: C1, C2, C3. Partial; see findings 2 and 3.
- G2: C4. Partial; see finding 4.
- G3: none; see finding 1.

**Findings**

1. BLOCKING, scope, `internal/landingshed` (the landing gate call; placement lives in `internal/gatecli/farmattempt.go`). No change builds G3. The landing gate still falls back to tier runs on this machine after a farm refusal.
   - Evidence: `internal/gatecli/farmattempt.go:520` says "A result with fallback set says nothing ran, so the tier can still run on this machine". `_lym/landing/summary.md`, under Design decisions, says "This change leaves that placement alone".
   - The board entry's `touches` lists `internal/gatecli`, so the work is in reach. There is no `Added after Discussion` entry or ruling dropping it.

2. BLOCKING, scope, `internal/landingshed/finalize.go:1214` and `internal/landingshed/finalize_queue.go:311`. G1 says a run keeps its place until a test of its own fails, but a lone run's own landing gate that fails with no failed run is not covered.
   - That gate failure still goes to the merge fixer.
   - `runFixer` → `keepOutOfBatches` gives the run `OutcomeFailed`, so it leaves later batches with no test of its own failing.
   - `_lym/landing/summary.md` says "A run landing alone whose own landing gate fails with no failed run is unchanged: it still goes to its merge fixer. This change covers the batch gate and its bisection." That is the writer's own scope cut, with no parent entry or ruling behind it.

3. BLOCKING, scope, `internal/landingshed/finalize_batch.go:472` with `internal/landingqueue/queue.go:273-283` and `internal/landingshed/finalize_queue.go:110-120`. G1's "holds its place" is not built for the leader that halts with `HaltNoFailingRun`.
   - The halt ends the leader's Finalize, leaving its queue entry with no outcome and a dead PID.
   - The next lock holder's queue upkeep runs `Prune`, which removes entries with `Outcome == "" && !s.Live(current)`. `takeBatch` and `othersQueued` already skip entries that are not live.
   - On resume, the entry is joined again with `JoinedAt: time.Now().UTC()`, so the leader goes to the back of the queue.
   - So the halt's reason text and the `doc.go` claim are false for the leader: "each keeps its place in the landing queue" / "each run of the batch keeps its place in the queue".

4. MEDIUM, scope, `internal/landingshed/finalize_batch.go:107-118` and `:244-249`. G2 is built only for the standing-pre-verify exclusion. These paths still land alone while live runs wait, and the change description names none of them:
   - a run whose landing takes or drops a pull request (`landsAtOnce`, `dropsBeamRecord`);
   - a failed-outcome run, which `decideLead` lets lead only after its fixer change is judged;
   - an `othersQueued` read failure, which answers false (`finalize_queue.go:319-324`).

   The fix is either to bring each path under G2 or to name each one as an exception in `_lym/landing/summary.md` for the parent to rule on.

Tool calls: none. Everything came from the inherited context. I created no throwaway repositories.
