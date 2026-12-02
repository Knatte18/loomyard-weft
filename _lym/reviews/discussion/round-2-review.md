---
verdict: BLOCKING
findings:
  - id: F13
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:87
    summary: D4's only named carrier is a budget-only flag, which a mixed result (budget finding plus test failure) never sets, so no rerun site can keep the first run's budget findings as lines 100-102 require; the landing flaky rerun returns the pass of the failed tests run alone and lands the over-budget package, and Webster's and Weaver's whole rerun pass writes the tree's verified entry, so a resume after their halt skips the gate
    fix: "In D4 (decision-record.md lines 86-89), replace the budget-only flag with one set whenever the gate's budget line is in the log, mixed result or not: the gate prints its budget line for every result that holds a budget finding, and `verifytree.Result` gains a field, such as `BudgetFindings`, read from that line the way `runnerCrashDetail` reads `RunnerCrash` in internal/verifytree/verify.go; a result is budget-only when that field is set and no test, build or other failure stands beside it, and the callers that branch on `Unjudged()` branch on budget-only. In lines 100-102, state the mechanism of the mixed rule: each site that reruns a failed result, the landing verify's `rerunTestFailure` (internal/landingshed/verifygate.go:386-417, whose rerun is `gateslot.FailedTestsCall` of the failed tests alone and never runs the budget check), Webster's end-gate rerun (internal/websterengine/verifygate.go:588-604) and Weaver's plan-level verify rerun (internal/weaverengine/verify.go:160-175), reads the field off the first result and, when its rerun passes, returns a budget-only result on the first result's log in place of the pass. State also what keeps a `lym loom resume` from skipping past the halt at Webster's and Weaver's sites, whose whole rerun runs the same command, so its pass writes the verified-tree entry for HEAD's tree (internal/verifytree/verify.go:499) that the next call skips on (verify.go:388): for example, the site drops that command's entry before it halts on a carried budget finding; unverified: whether verifytree has a call that drops one command's entry, since only `withPass` and `writeRecord` were read. In D2 (line 41), say a package that failed or was killed in the first run is not checked, so D2 does not contradict D3's rule for a re-run in which a test fails (lines 66-68). In the D4 acceptance criterion (lines 158-160), make the mixed row assert, at the landing verify, Webster's verify gate and Weaver's plan-level verify, that a rerun pass returns a budget-only result, and at Webster's that a resume after that halt runs the gate again."
prior:
  - id: F1
    status: resolved
    answer: D4 now names the flag read from the gate's budget line and the classes of site that branch on it; the queue-batch give-up lands each run alone through `leadBatch`'s existing false return (internal/landingshed/finalize_batch.go:107-113).
  - id: F2
    status: resolved
    answer: D4's Bound states the mixed rule F2 asked for word for word; that the flag D4 names cannot carry it is the new F13, located at the flag's definition.
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
    answer: D3 states the re-run's verdict with a failing test; that verdict now rests on D4's mixed path, whose missing carrier is F13.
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
  - id: F11
    status: resolved
  - id: F12
    status: resolved
---

### [BLOCKING] A mixed result's budget findings have no carrier through a rerun

**Location:** `_lym/discussion/decision-record.md:87`

**Issue:** D4 defines the one new `verifytree.Result` field as a budget-only flag, and has callers branch on it the way they branch on `Unjudged()`.
A result that holds a budget finding beside a test failure is not budget-only, so the flag is unset and no field on the first result says it held budget findings.
Lines 100-102 still require every rerun to keep them.
At landing, `rerunTestFailure` reruns the failed tests alone through `gateslot.FailedTestsCall`, which runs no budget check, and returns that second result as the one `check` judges (`internal/landingshed/verifygate.go:398-417`).
A flaky pass of the failed test then lands the over-budget package at Finalize, the last check before the parent.
D3 lines 66-68 send every re-run with a failing test down this path, so the record states the guarantee but gives no mechanism the callers could read.
At Webster's end gate and Weaver's plan-level verify, the whole rerun runs the same command, and its pass writes the verified-tree entry for HEAD's tree (`internal/verifytree/verify.go:499`) before the site can halt on the carried finding.
`lym loom resume` then gets `StatusSkipped` (`verify.go:388`) and passes without the cut D4 sends the run back for.
All four lenses reached this defect.
D2 line 41's "a package that failed or was killed is not checked" reads as contradicting D3's re-run rule, which invites an implementer to drop the very finding the carry must keep.

## Rejected

- Killed re-run fails on one noisy measurement with a "cut the tests" way forward (interactions F-C, walkthrough W2, bound-breaker 3): a real design gap D3's rationale contradicts, but below BLOCKING, since its worst case is a halt the parent resumes and nothing lands wrong. In an incremental round a new finding is raised only at BLOCKING.
- `lym gate red-first` is neither exempted by D2 nor among D4's sites (existing-paths 3): MEDIUM at most, and D2's lines 38-43 are not a changed hunk this round, so the incremental rule bars it.
- A cold fixer still sees the budget line through the full log path or log tail (existing-paths 4): LOW. The parsed failures, which are what the fixer is told to fix, exclude it, and the incremental rule bars a new finding below BLOCKING.
- Webster and Weaver's verified-tree entry after a mixed rerun pass, raised as a separate BLOCKING (bound-breaker 2) and as MEDIUM (existing-paths 2, walkthrough W3): folded into F13. On its own it is not BLOCKING, because Finalize's own call re-measures every touched package (its `--diff` narrowing still selects them, `internal/landingshed/finalize.go:1340-1348`).
- D2 line 41 against D3 lines 66-68 (interactions F-A): folded into F13's fix as the same carry path.
