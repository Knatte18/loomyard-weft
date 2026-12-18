```yaml
lens: code-scope
outcome: reported
```

I traced the diff's changes to the board entry's goal points and to the record's Added after Discussion entries, using the code-scope lens.

**Changes and the decision each traces to**
- **`copyHubTemplate` and its callers** (`smoke_helpers_test.go:393-405`, plus every `hubforge.Copy*` call rerouted through it, tier2 files included): traces to D2, "one copy helper".
- **Template folding**: pair, pushed pair, backend pair, beam, queue and providerless hubs. Family-named registrations are removed, and families add pairs to their own copy. Traces to D2, "one registered template per hub shape".
- **`waitForFixtureProcessesToExit`** polls on a ticker channel instead of `time.Sleep`. Traces to D2 and to the entry's clause on the cleanup's timer.
- **Removed per-fixture `waitForFixtureProcessesToExit` calls** (bootstrapheal, hubevents, resumerefusal, badReedUp): forced by the helper, which now registers the cleanup.
- **Queue family cut to its flows**, with `queueHubRegistration` folding four templates: traces to D3.
- **`internal/landingshed/finalize_queue_rules_test.go`**: traces to D3 (tier0 rows for dropped subtests) and to D1's "new test file of its own".
- **Parent push cut to two flows**: traces to D4.
- **`internal/runpusher/parent_cases_test.go`**: traces to D4 and D1.
- **Local landing**: the GitHub-wait steps are dropped, and `locallanding_rules_test.go` is added. Traces to D4 and D1.
- **Local landing's new step `ARefusedPushOfTheParentReadsAsRefusedWithItsWayForward`**: traces to D5 and D9. It is the `ParentPushState` seam's one remaining step; it replaces the dropped step that read it.
- **New `internal/loomcore` files** (`aheadreads`, `commitpathspecs`, `landingreads`, `landrecheck`, `runnotices`, `wiringseams`) **and the wiring call sites** in the four production files: trace to D5 and to the entry's Exports clause.
- **Deleted tier0 tests and rows** whose rule moved to loomcore (`TestRowEntry`, `TestBeamUpWarningLine`, `TestPawlRecheckLines`, the pathspec and pause rows): forced by D5's moves.
- **readsfamily, wiringfamily and wiring tests** keep one step per seam kind, enter through deps constructors, wiring members or verbs, and drop core-decided steps: trace to D5 and D9.
  - Dropped steps whose rules are held elsewhere: circling refusals (`review_test.go`), drift verdict (`driftengine/verdict_test.go`), `ValidateSlug` rows (`boardengine/task_test.go`), tree-scope key refusal (`darnengine/config_test.go:197`), ahead-of-upstream stop (`landingshed/finalize_test.go:1237`).
  - Removed rows the parent's F2 ruling accepted: the `PairSlugOf` and owner-verdict rows and the tent case.
- **Autonomy test renamed and moved onto the pair hub**: forced by D2's fold of `wiringBeamRegistration`. Dropping the `halts` row traces to D5's "one step per seam kind", since the keys decide at every level.
- **`cmd/lym/filelength_test.go` ratchet entries** at 1611 and 1160, matching `wc -l`: traces to D5.
- **Study report preamble and README index entry**: forced by PATTERN-research-preamble, since the change acts on the 2026-12-10 study.
- **Commit e41b83a** (runpusher file-header wording): forced by the new runpusher test file.

**Each decision and the changes that build it**
- **D1 clauses** (A first, new row files, B and C leave `landingdeps.go`): built, since the new landingshed and runpusher rows each sit in a new file.
- **D2 whole**: built. Only `smoke_helpers_test.go:402` calls `hubforge.CopyRegistered`.
- **D3 whole**: built, but two extra kept steps depart from it (F-1).
- **D4 whole**: built.
- **D5 whole**: built, with one ref literal left (F-2).
- **D8**: built. No gitrepo method is added and no read changes client.
- **D9**: built for the steps reviewed.
- **D10 clauses**: the change description states that no baseline is raised and every family is under its bar. Setting the baseline happens at landing, so there is nothing to check in the diff.
- **Exports clause**: each new loomcore function has a caller in the four wiring files, and no production symbol is added to landingshed or runpusher.
- **Added after Discussion entries** (D8 answer to aim 2 and engine reads out of scope; A depends on autonomy-two-levels; aim 2; D, E and F wait): there is no code to build, and the diff adds no in-process read. None is violated.

**Findings**

F-1
- Severity: MEDIUM
- Class: decision
- Location: `internal/loomcli/finalize_queue_integration_test.go`, phase `AFailedEntryRemovalKeepsDone`, and `internal/loomcli/finalize_queue_bisect_test.go`, the culprit-leader phase.
- Summary: D3 says the queue keeps four flows and that "Every other subtest" of the four tests goes. The diff keeps two subtests beyond the four flows' lead steps: the failed entry removal and the culprit leader's hand-off to its fixer. The change description records this as a design decision, citing that no table row drives either case. No ruling covers it, so the fixer should leave the steps in place and defer the call to the run's parent, who either rules the kept steps in or has them dropped.
- Evidence: decision record D3 (line 77); diff 005, lines 705-707 (the kept phase); `_lym/landing/summary.md`, lines 98-100.

F-2
- Severity: LOW
- Class: scope
- Location: `internal/loomcli/pawlwiring.go:212`
- Summary: D5 moves the ref-name rules into loomcore, and `LocalBranchRef` now names `refs/heads/&lt;branch&gt;` at the other `HeadHoldsCommitsNotIn` call sites. `pawlwiring.go:212` still builds `"refs/heads/" + origin.ParentBranch` inline, so the move is incomplete in one of the four files. The fix is to call `loomcore.LocalBranchRef(origin.ParentBranch)`.
- Evidence: grep of the four wiring files for ref literals (`pawlwiring.go:212`); `landingdeps.go`'s `pullRequestDepsGuardedBy` hunk in diff 006 (lines 250-251).

F-3
- Severity: NIT
- Class: scope
- Location: `internal/loomcli/smoke_helpers_test.go:446-449`
- Summary: The board entry says the cleanup "waits on a timer inside a select". The diff waits with a bare `&lt;-poll.C` receive on a ticker, with no select. The aim, a wait the sleep sampler does not count, is met, so this is a difference of form only.
- Evidence: diff 010, lines 168-172; the board entry's Takes clause.

**Tool calls**
1. Grep of landingshed test rows, loomcore, darnengine and fabricengine tests, and harden tests: the manifest held no proof that dropped queue and tree-scope cases are held elsewhere.
2. Grep of darnengine config refusals, the `darnTreeScope` and `recipeTrees` sites, and the holders of circling-refusal, drift-verdict, `ValidateSlug`, autonomy-level and plan-review-skip tests: needed to check whether each dropped wiring step is held by another row.
3. Grep of landingshed rows for "ahead of upstream" and owed parent push, runpusher interval rows, `darnwiring.go:105-160`, and rename-read tests: needed to check the dropped local-landing and tree-scope steps against existing rows.

I created no throwaway repository.
