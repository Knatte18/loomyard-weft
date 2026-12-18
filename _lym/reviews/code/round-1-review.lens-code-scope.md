```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the amended board entry's Goal points and the Added-after-Discussion entries, and checked whether each decision is built.

**Decisions (Goal points of the amended entry, plus the added entries) and the changes that build them**
- **Takes** (A, then B, C and D in order; new landingshed and runpusher rows in files of their own; B and C leave `landingdeps.go`; `export_test.go` and `builderbudget_test.go` change only under D2): built by changes 1–5 below. The new row files are `internal/landingshed/finalize_queue_rules_test.go`, `internal/landingshed/locallanding_rules_test.go` and `internal/runpusher/parent_cases_test.go`. `export_test.go` and `builderbudget_test.go` are unchanged.
- **Takes, D2 cleanup wait**: built by change 1. The new wait is a receive on a ticker channel, not a select. `internal/testkit/costkit/costkit.go:14` counts "a timer inside a select or a channel receive" as no sleep, so this holds.
- **Takes, D10 clauses** (lower or set baselines, state no raise, a family over its bar drops steps): nothing for the diff to build. `pattern/PATTERN-test-speed.md:347-349` sets and lowers baselines at landing. The summary states no raise, and every bar is met.
- **Delivers D2**: change 1.
- **Delivers D3**: change 2.
- **Delivers D4**: change 3.
- **Delivers D5**: changes 4 and 5.
- **Delivers D8**: holds. No `internal/gitrepo` method and no `gitrepoboundary_test.go` line is added.
- **Delivers D9**: partly built by change 5. Four kept steps enter below a constructor or member (finding 1).
- **Exports**: built by changes 1 and 4. `copyHubTemplate` exists, and every new `loomcore` function is called from one of the four wiring files.
- **Added after Discussion (arbiter) F10, D8 answers aim 2**: nothing to build; the diff moves no read in process.
- **Added after Discussion (arbiter) F11, A depends on autonomy-two-levels**: board and record ordering only; nothing to build in the diff.
- **Added after Discussion (parent), aim 2 answered by D8**: nothing to build.
- **Added after Discussion (parent), D, E and F wait on the two tasks**: board ordering only; nothing to build.

**Changes and the decision each traces to**
1. `copyHubTemplate` in `smoke_helpers_test.go`, the ticker wait, and every `hubforge.Copy*` call routed through it (tier2 `smoke_test.go`, `smoke_driverstrand_test.go` and `integration_driverbootstrap_test.go` included). The family-named registrations fold into the pair, pushed-pair, backend, beam, queue and providerless hubs, and the per-test `waitForFixtureProcessesToExit` calls go: **D2**. The fold forces the edits to the records, history, prepush, pusher and arras tests.
2. Queue family cut to four flows, plus `landingshed/finalize_queue_rules_test.go`: **D3**.
3. Parent push cut to two flows and local landing to its real-merge steps, plus `runpusher/parent_cases_test.go` and `landingshed/locallanding_rules_test.go`: **D4**. Commit e41b83a9 only words that new file's header: forced.
4. New `loomcore` files (`aheadreads`, `commitpathspecs`, `landingreads`, `landrecheck`, `runnotices`, `wiringseams`) with their tests, the wiring call sites, and the `cmd/lym/filelength_test.go` ratchet (1166 and 1611, which match `wc -l`): **D5**. The deletions in `landingdeps_test.go` (`TestRowEntry` and two `PauseRequested` rows) and `pawlwiring_test.go` (`TestBeamUpWarningLine`, `TestPawlRecheckLines`) are forced by the moves.
5. The `readsfamily_*`, `wiringfamily_*` and `wiring_*` cuts and rewrites: **D5** and **D9**. Renaming the autonomy test and dropping its halts row fall under D5's one step per seam kind.
6. `docs/research/README.md` and the `test-speed-deep-analysis-2026-12-10` report outcome: forced by PATTERN-research-preamble for the part that records this change's outcome. The removal of earlier tasks' recorded outcomes traces to no decision (finding 2).

**Findings**

1. **MEDIUM, class `scope`.** `internal/loomcli/wiringfamily_pairhub_test.go`, `wiringfamily_pairbudget_test.go` and `readsfamily_landing_test.go`. D9 is not built for four kept tier1 steps; each enters through a helper below a deps constructor or `loomCLI` member, which D9 forbids ("never through a helper below such a constructor or member").
   - Pair slug calls `pairSlugOf(resolved)` (diff 012, line 84).
   - Run owner calls `runOwnerVerdict(taskLocation, slug, identity)` (diff 012, line 440), below the member `ownerOf`.
   - Risk budget calls `withHubRiskBudget(...)` (diff 011, line 405).
   - Tented record commit calls `pullRequestRecordCommitter(check, taskLocation, func() bool { return true })` (diff 009, line 280).

   The change description admits the departure (`_lym/landing/summary.md:66-67`: "bar the pair slug, risk budget, run owner and tented record commit steps, which call their function directly"), but no commit carries a `Pattern-Departure:` trailer and no ruling settles it. Fix: enter each step through a constructor or wiring member (`c.wire` or `c.arm`, `ownerOf`, the landing deps' `PullRequest.CommitRecord`). If no member reaches a step's path, drop the step once a core row holds its rule, or defer it to the parent.

2. **LOW, class `scope`.** `docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md:8-38` and `docs/research/README.md:569-570`. The outcome rewrite deletes the recorded outcomes and measured figures of earlier tasks (`ts-loomcli-queue-flows`, `ts-loomcli-parent-push`, `ts-loomcli-families`), such as 32,424 → 16,063, 15,587 and 16,334 git processes, the medians and the 324 builder cap. It also folds rank 5 out of the `ts-loomcli-pusher` clause. The forced preamble update asks only that this change's outcome be added; removing other tasks' records traces to no decision (diff 003, lines 9-38; diff 002, lines 9-10). Fix: keep the earlier tasks' outcome clauses and append this change's outcome.

Tool calls:
- Grepped `internal/testkit/costkit/costkit.go` for its wait rule and the diff for baseline or cost files: needed to judge the D2 ticker wait and the D10 clause, which the context lacked.
- Grepped `pattern/PATTERN-test-speed.md` and `internal/gatecli/doc.go` for where baselines are set: needed to judge whether the D10 baseline clause needs a diff change.

No throwaway repository was created.
