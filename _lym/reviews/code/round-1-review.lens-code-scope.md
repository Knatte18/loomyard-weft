```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points and the `Added after Discussion` entry, and checked that every decision has a change building it.

**Decisions**
- G1, fold per-test or per-subtest hub/repository builds into ordered flows: built by C1, C2 and C6.
- G2, reuse one fixture across steps, and a failed step ends the flow: built by C2 (`if !t.Run(...) { return }`). C1's shared fixture is built once and read only.
- G3, keep every rule the deleted tests checked: built by C1 (per-arm totals, narrowed Card pack lines) and C6. Whether each rule is still checked as strongly belongs to the correctness and affected-set lenses.
- G4, change no production code: holds. `git diff --stat` shows only `tools/forkaudit/forkaudit_integration_test.go`.
- G5, a small fold: does not apply, because the package sheds cost and the summary states the figures.
- Measure, before and after processes, git calls and top-level tests: built by the summary table (317→174, 268→138, 4→4).
  - Before matches the tier2 baseline in `lym gate report` package_costs (processes 317, git_calls 268).
  - After matches the newest tier2 cost (174/138), measured on host septim. This machine is Neve, so that is not a local call.
  - There are 4 top-level functions: Refusals, Report, TraceCrossCheck, PlanSection.
- ADA1 (parent, 2026-12-20), one more after call on tip e7f0057c3: built. The tier2 call `1797753775128515245-524764` started at 09:02:57 on septim. That is after e7f0057c3 was committed (09:02:03), and it is the only tier2 call after that commit. Its 174/138 is what the summary reports.

**Changes**
- C1, `TestForkauditTraceCrossCheck` runs on one hub, one records repo and one script run. The per-row subtests assert on the shared report, and the per-arm cross-checked totals replace `wantCrossChecked`. Traces to G1 and G3.
- C2, `TestForkauditReport` rows become ordered `reportStep`s over one `auditDirs`. Transcripts are placed once, and the second-run step compares against `fullReport`. Traces to G1 and G2.
- C3, `recordsRepo` builds the repo from one `git fast-import` stream after `git init`. Traces to the goal's aim of a clear drop in processes and git calls (Why and Measure). It is a cost cut to the fixture builder rather than a fold, but it is within the goal's purpose.
- C4, the new `auditReport` helper, also used by `TestForkauditPlanSection`. Forced by C1 and C2, which share one run, exit-code check and read. `TestForkauditPlanSection` becomes a third caller of the same contract.
- C5, the `mainForks` comment change. Forced by C2 (the report rows became steps).
- C6, the missing-records row is replaced by a second `--runs rb` run with no records directory. Traces to G3; it keeps the top-level and subtest count at the merge base, per the e7f0057c3 commit message.

**Findings**
None. Every change traces to a decision or is forced by one, and every decision has a change that builds it.

No throwaway repository was created.

Tool calls:
1. `lym gate report --help`: to learn the verb's output keys, which my context lacked.
2. `lym gate report --slug test-fold-forkaudit` package_costs and tier_runs: to check the summary's before and after figures against the recorded measurements, which my context lacked.
3. `hostname` and the report's calls: to confirm the after call ran on the farm and not on this machine (Neve), and to get the call ids.
4. `git log -3` with commit times: to tie the after call to tip e7f0057c3, as ADA1 asks.
