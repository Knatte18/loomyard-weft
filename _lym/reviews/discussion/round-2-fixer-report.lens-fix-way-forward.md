```yaml
lens: fix-way-forward
outcome: reported
```

Task: check through the fix-way-forward lens that each way forward the fix introduced can be carried out and leads to progress.

**Findings**

1. **LOW.** The fix leaves no way forward when a serial test reads above 1 s.
   - **Changed text:** the fix deleted the fourth Open risks bullet. It also added to D6: "At `ba53a2d4d` the longest reads 0.90 s and the sum 3.85 s, as Constraints states, so no test needs a bound of its own."
   - **Issue:** D6 and the D6 acceptance bullet still require every serial test to be at most 1 s alone. The deleted bullet was the only text that said what happens when one reads above that: the task states the figure and the bound or the Scope is reopened.
   - **Evidence:**
     - `TestHubEvents_WritingVerbsRecordOneEventEach` read 0.90 s at a load of 11.86. That leaves 10% margin, while D1's load rule accepts calls up to load 12 and the Constraints note figures that rose 2.4 times under load.
     - D6's one remaining lever cannot bring a test under 1 s. That lever is "Serial steps over one hub shape may share one serial test", and merging steps only makes a test longer.
     - D1's own step ("one above 1 s there is run alone the same way, for D6's serial bound") ends at a measurement and names nothing to do after it.
   - **Suggested change:** say in D6 what a task does when a serial test reads above 1 s alone, for example that it states the figure and raises that test's bound within the 6 s sum. The review's fix (3) offered exactly that option.

The other new steps can be carried out:
- **D1's `lym gate status` reads at the call's start and end:** status lists each held slot with its worktree, tier and pid, so another run's slot is identifiable. A slot held at the start read under `--wait` may only make a call be redone that did not overlap. That costs a retry and still makes progress.
- **The overlap and load rules on the `-run` alone calls:** these can be carried out.
- **D11's load rule:** this can be carried out.

Outside my lens: Constraints says each test ran "alone", but the call selected all twelve with one alternation `-run`, while D1 prescribes `-run '^&lt;Test&gt;$'` per test. The fix-claims or fix-consistency lens should judge that.

Throwaway repositories: none created.
Tool calls: none.
