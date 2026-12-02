```yaml
lens: walkthrough
outcome: reported
```

Walkthrough: D1–D6, one concrete case each.

- **D1:** hub layer sets `package_budget_exempt: [{package: example.com/m/internal/slow, budget_sec: 300}]` with default 60. Loading accepts it; an entry with `budget_sec: 50` is ignored with a warning. A task session's write is refused because the key is `Guard`. **Purpose met.**
- **D2:** a `finalize` tier with `covers` runs two `go test` commands, and a package's closing `pass` events read 40 s and 30 s. That sums to 70 s against 60. A `(cached)` event adds 0 s and leaves the package unmeasured. **Purpose met.**
- **D3, touched package over and re-run under:** first run 75 s, re-run 55 s. The lower time, 55 s, counts, and the package passes with a notice. **Purpose met.**
- **D3, re-run killed:** first run 75 s, and the re-run is stopped by memory pressure. The first measurement stands, so the call fails, and D4 halts with "cut the package's tests". **Purpose missed** (finding W2).
- **D3, re-run with a failing test:** the result is mixed and goes on to D4's mixed path. **Purpose missed** through that path (finding W1).
- **D4, budget-only at Webster's end gate, Weaver's verify, landing and the batch chain:** each halts or gives up the batch on the flag, with no rerun and no fixer. **Purpose met.**
- **D4, mixed result at the landing flaky rerun:** the budget finding is dropped on the rerun's pass. **Purpose missed** (W1).
- **D4, mixed result at Webster's end gate or Weaver's plan-level verify, then a whole rerun that passes:** the pass record lets `lym loom resume` skip the gate. **Purpose missed** (W3).
- **D4, queue-batch chain gate with a budget-only result:** `leadBatch` gives up, the leader lands alone through its own Finalize gate, and a later batch repeats the give-up until the culprit lands alone and halts. It terminates. **Purpose met.**
- **D5:** Finalize with `mergedUpToDate` and no pass by another call makes an un-narrowed call. The exempt package measures 50 s, so a droppable notice is printed and recorded, and `lym gate report` lists it. A merge-in that brought parent commits sets `tier0Base`, the call is narrowed, and no notice is printed, as the decision says. **Purpose met.**
- **D6:** the orch reads Finalize tier-run records of scope form `all` and sets ceilings right after the rebuild. **Purpose met.**

## Findings

**W1: BLOCKING, design, `_lym/discussion/decision-record.md:86-87,100-102`**
- **Summary:** for a mixed result, D4's only carrier is a *budget-only* flag, which a mixed first run does not set. The landing flaky rerun runs `FailedTestsCall` over the failed tests alone, and on a pass `rerunTestFailure` returns that second result. `check` then judges it, so nothing holds the first run's budget findings and the over-budget package lands. The record says the rerun's verdict "keeps the first run's budget findings" but names no field or line on the first result that callers read for it. D3's re-run-with-failing-test case (line 66-68) routes into exactly this path.
- **Evidence:**
  - `internal/landingshed/verifygate.go:365-367` and `:398-416`: the rerun runs the failed tests alone, and the second result is returned and judged in place of the first.
  - `internal/gateslot/tiers.go:574`: `FailedTestsCall` builds a call of the named tests only.
  - `internal/weaverengine/verify.go:172-175`: Weaver likewise returns `Passed` on a rerun pass.
- **Fix:** name a flag or field set whenever a result holds any budget finding, mixed included. Each rerun site carries that from the first result into the verdict it returns, and judges a rerun pass as budget-only.

**W2: MEDIUM, design, `_lym/discussion/decision-record.md:61,65`**
- **Summary:** a re-run stopped by memory pressure, a shortage or a runner crash counts as killed, so the first, noisy measurement stands. The package then fails, and D4 halts with "cut the package's tests". D3's own rationale is that one measurement is not stable enough to fail on, yet the case where the environment demonstrably interfered fails on that one measurement, with a way forward that does not fit an environment stop.
- **Evidence:**
  - `internal/gatecli/tierrun.go:546-591`: the existing reruns treat these stops as "judges no code".
  - `internal/verifytree/verify.go:107-120`: `Unjudged()` treats the same stops as judging no code.
- **Fix:** a killed re-run leaves the package unjudged by the budget, noticed only, or makes the result unjudged and halts with the existing `Unjudged` way forward, never the cut.

**W3: MEDIUM, design, `_lym/discussion/decision-record.md:100-102`**
- **Summary:** for a mixed result at Webster's end gate or Weaver's plan-level verify, the whole rerun is the same command. When it passes, with the flaky test passing and the touched package under budget in both of its new runs, `verifytree.Verify` writes the pass record for HEAD's tree. D4 then halts on the carried first-run finding for the parent. A `lym loom resume` with no change gets `StatusSkipped` and passes, so the halt is cleared without the cut D4 sends the run back for. The record does not say that a carried budget finding must keep the tree's pass record from standing.
- **Evidence:**
  - `internal/verifytree/verify.go:388` (skip on a recorded tree) and `:499` (pass written).
  - `internal/websterengine/verifygate.go:588-605`: Webster's rerun pass.
  - `internal/weaverengine/verify.go:168-175`: Weaver's rerun pass.
- **Fix:** have a carried budget finding withhold or remove the tree's pass record for that command, or have the halt's resume run the gate again.

Tool calls:
1. Grepped `FailedTestsCall`, `FailedTests` and `TierRunFailures` in `internal/gateslot`, to see what the landing flaky rerun runs. The manifest held only their call sites.

No throwaway repository created.
