---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: handler
    location: _lym/landing/summary.md:10
    summary: No lym verb ties the summary's after figures (174 processes, 138 git calls) to the tier2 farm call the record names, and package_costs' tier2 latest for the package reads 317/268
    fix: "Leave the summary's figures in place and defer this finding to the run's parent. The record's added entry allows no further gate call, so the fixer cannot re-measure. What `lym gate report` shows: package_costs for tools/forkaudit gives tier 1 latest processes 174 and git_calls 138, and tier 2 latest processes 317 and git_calls 268. Both are measured 2026-12-20T09:04:56 on septim, which is the darn-write call's start (call 1797753820200597757-531810, a tier1 run). The tier2 call the added entry names (call 1797753775128515245-524764, started 09:02:57 on septim, after tip e7f0057c3) appears in tier_runs only with wall and cpu seconds; no verb prints its per-package counts. The parent chooses one of two: confirm that call 1797753775128515245-524764 measured 174/138 and keep the table, or have the after column name the call it came from (the darn-write tier1 run on the same tip) in the summary text under the table. Unverified: the per-call package counts of either call, which no lym verb reports."
---

### [MEDIUM] The after figures cannot be tied to the tier2 call the record asks for

**Location:** `_lym/landing/summary.md:10`

**Issue:** The record's Measure section asks for the after figures from one `lym gate test --tier tier2 --host farm` call on the branch tip, and the parent's added entry names that call on tip `e7f0057c3`.
The summary reports 174 processes and 138 git calls after.
In `lym gate report`, package_costs shows those figures as the package's **tier 1** latest, measured at 09:04:56, the start of the darn-write call.
Its **tier 2** latest, at the same second, is 317 processes and 268 git calls, the same as the before baseline.
The tier2 call at 09:02:57 appears only in tier_runs, which gives wall and CPU seconds and no per-package counts.
The drop is likely real, since the darn-write tier1 run on the same tip ran the package's tests, all of which are tier1.
But the figure does not come from the call the record names, and the tier2 latest the verb reports contradicts it.
The code-scope lens read 174/138 as the tier2 latest; package_costs lists it under tier 1.
Figure no lym verb reports: the per-package processes and git calls of tier2 call `1797753775128515245-524764`.

## Holistic review

- Fasit: the diff folds the trace cross-check's per-row hub and records repository into one shared build, and the report rows into one ordered flow that stops at the first failed step.
  It keeps every former row's rule as a subtest assertion or a step, changes no production code, and keeps four top-level tests and the merge base's subtest count.
- The per-arm cross-checked totals match a hand count over `report.jq`'s crosscheck rule: raf 4, file 5, none 1, card 3, trace:perhand 1, unknown 3.
  Counting `rr` as cross-checked would move file to 6, so the old `file 0` check still fails on that break.
- The two narrowed `wantNotReport` strings match `report.jq:116`'s disagreement line format.
  They pin the same rule for `agent-rt` and `agent-rw` that the old section-absent check did when each fork had a report of its own.
- `recordsRepo`'s fast-import stream builds the same refs, single parent and trees as the former per-run git calls, for every ref kind and for plan cards.
  `exec.Command("git", …)` is what `execkit`'s package doc requires for git, and the package's `TestMain` makes the git environment hermetic for the whole process.
- Commit messages and the summary's other claims (only one file changes, four to six git calls per run before, two git processes per build after) match the diff.
  Merge danger `two-way` with blast radius `tests` fits a test-only diff.

## Rejected

- None of the lenses raised a finding, and nothing was rejected.
