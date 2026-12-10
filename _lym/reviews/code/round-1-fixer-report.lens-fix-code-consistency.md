```yaml
lens: fix-code-consistency
outcome: reported
```

Lens fix-code-consistency: checking that the change set agrees with its siblings, and that each finding's set is covered.

Findings whose set I left unchecked: none. I reran the searches for F1 (Backstop and Prune call sites, `1b2a` references) and F3 (the `runsHubStartStates` and `newRegisteredRunsFixture` users). F2 and F4 have no set.

1. **MEDIUM**: `_lym/landing/summary.md` intro, line 6, is now stale.
   - **Text:** "and moves the two rules that had no pure test into `internal/landingshed`."
   - **Summary:** The fix changed `## What changes` to say landingshed "gains three pure decisions" and added a `queueUpkeepOrder` bullet. The intro two sentences above it still says two rules, so the description now contradicts itself.
   - **Evidence:** summary.md:6 says "the two rules". The edited bullet at summary.md:19 says "gains three pure decisions".

2. **LOW**: `_lym/landing/summary.md`, the `## Where each old phase went` table, has no row for the cut phase the fix now covers.
   - **Summary:** The table gives the other two new pure tests rows naming the old phase each replaced: "Parent moved at every batch gate" maps to `TestMayBuildChain_…` (new), and "Pushes skipped write no ledger landing" maps to `TestDecideHandOff_…` (new). The dead-leader prune-order phase, `AMoveWhoseLeaderDiedGetsItsLandingsBeforeAnyEntryIsPruned`, which `TestQueueUpkeepOrder_BackstopsBeforeItPrunes` now replaces, gets no row. Its twin rows were updated and it was not.
   - **Evidence:** In summary.md the table rows at lines 35–36 mark the new tests. No row names the dead-leader move or `TestQueueUpkeepOrder_BackstopsBeforeItPrunes`; only the Design decisions bullet does.

Checked and consistent:
- The `Prune` doc at `internal/landingqueue/queue.go:272` says "The caller runs it only after Backstop", and that still holds through `queueUpkeepOrder`.
- `parentalign.go:288-292` calls `Backstop` alone with no prune, so it is no twin of step 1b2a.
- No other `1b2a` reference exists.
- F3: `newRunsFixture` exists at `runshub_helper_test.go:70` and is the only user of `runsHubRegistration`. `finalize_queue_integration_test.go:106` reaches `newRegisteredRunsFixture` directly, so the new doc is accurate.
- F4: the `pushParent` doc agrees with `decideHandOff`'s rows.

I created no throwaway repositories.

Tool calls:
- Grep for `1b2a`, prune wait, `Prune()` and the `runsHubStartStates` users, plus a read of `parentalign.go` at the `Backstop` call, because the context held none of those sibling sites.
- `grep` of the function names in `runshub_helper_test.go` and the D3/D4 line of summary.md, to confirm `newRunsFixture` exists, since the context showed only lines 15–34 of that file.
