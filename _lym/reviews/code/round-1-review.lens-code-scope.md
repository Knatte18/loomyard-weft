```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which traces each change in the diff to a decision in the decision record and each decision to the changes that build it.

**Decisions** (the answer key is the decision record alone: the Goal's points, which point at D1–D5, D8, D9 and D10, plus the record's four `Added after Discussion` entries)
- Goal/D1 — the part builds tasks A, B, C and D in that order. New landingshed and runpusher rows go in new test files of this part's own. `export_test.go` and `builderbudget_test.go` change only under D2. Built by changes 2, 3 and 4. Both files are untouched, as the summary says.
- Goal/D2 (A) — one template per hub shape, one copy helper, the cleanup on every copy, tier2 included, and a cleanup wait that is not `time.Sleep`. Built by changes 1, 7 and 8.
- Goal/D3 (B) — four queue flows, with landingshed rows first. Built by change 2.
- Goal/D4 (C) — two parent push flows, local landing keeps its real-merge steps, runpusher and landingshed rows first. Built by change 3.
- Goal/D5 (D) — rules into loomcore with tier0 rows; one step per seam kind in the reads, wiring and `wiring_*` tests; ratchet entries lowered. Built by changes 4, 5 and 6.
- Goal/D8 — no `gitrepo` read moves in process. Nothing in the diff touches `internal/gitrepo` or `cmd/lym/gitrepoboundary_test.go`, so it holds by omission.
- Goal/D9 — the tests left enter through verbs, deps constructors or wiring members. Held by change 5. Whether each step's entry point complies is the other lenses' to judge.
- Goal/D10 clauses — lower or set the cost baselines, state no baseline raise, and a family over its bar drops more steps. The summary states "No package cost baseline is raised". Every family is under its bar, so no further drop is due. No baseline file is tracked in the repository (see the tool line below), so the baseline write is the landing's job and outside the diff.
- Added after Discussion (arbiter) "D8 answers aim 2" — no read is added beneath the verbs. Satisfied by omission.
- Added after Discussion (arbiter) "Task A depends on autonomy-two-levels" — task ordering, which the diff does not carry. Not applicable.
- Added after Discussion (parent) "Aim 2 answered by D8" — same as the arbiter entry. Satisfied by omission.
- Added after Discussion (parent) "D, E and F wait on run-machinery-core and autonomy-two-levels" — ordering and rebase, which the diff does not carry. Not applicable.

**Changes and what each traces to**
1. `copyHubTemplate`, the ticker wait in `waitForFixtureProcessesToExit`, and the registrations folded into pair, pushed-pair, backend-pair, beam, queue, runs and providerless hubs (`smoke_helpers_test.go`, `hubfixture_helper_test.go`, `aheadawait_integration_test.go`, `wiringfamily_backendhub_test.go`, `smoke_test.go`, `readsfamily_beamhub_test.go`, `finalize_queue_integration_test.go`): D2.
2. Queue flows cut to four, plus `internal/landingshed/finalize_queue_rules_test.go`: D3.
3. Parent push cut to two flows, local landing steps cut, the added step `ARefusedPushOfTheParentReadsAsRefusedWithItsWayForward`, `internal/runpusher/parent_cases_test.go` and `internal/landingshed/locallanding_rules_test.go`: D4. The added step keeps the wired `ParentPushState` seam on a real path, so it also traces to D9.
4. The new `internal/loomcore` files (`aheadreads`, `commitpathspecs`, `landingreads`, `landrecheck`, `runnotices`, `wiringseams`) with their tests, the edits to `wiring.go`, `landingdeps.go`, `aheadwiring.go` and `pawlwiring.go`, and the `cmd/lym/filelength_test.go` ratchet entries: D5.
5. Steps cut and re-entered in `readsfamily_*`, `wiringfamily_*`, `wiring_commitstatus_test.go`, `landingdeps_test.go` and `pawlwiring_test.go`: D5 and D9. The autonomy test's rename and its dropped `halts` row also trace to D5's one step per seam kind.
6. `docs/research/README.md` and the 2026-12-10 report's outcome preamble: forced by changes 1 to 5, through PATTERN-research-preamble.
7. History, records, hub events, notice, PR-review, pusher, prepush-skip, arras, tier2 driver and smoke files moved to `copyHubTemplate` or the folded templates: forced by change 1, since D2 asks for every copy in the package, tier2 included.
8. The explicit `waitForFixtureProcessesToExit` calls dropped from `bootstrapheal_integration_test.go`, `resumerefusal_integration_test.go`, `hubevents_integration_test.go` and `newBadReedUpFixture`: forced by change 1, because the helper now registers that cleanup.
9. Commit `e41b83a90` rewords the header of `parent_cases_test.go`: part of change 3's new file.

**Findings:** none. Every change traces to a decision or is forced by one that does, and every applicable decision has a change that builds it.

Tool calls:
- `git diff --stat` over the range, plus `git grep` for tracked cost-baseline files: my context did not show whether D10's baseline lives in a tracked file the diff should change. None is tracked.

I created no throwaway repository.
