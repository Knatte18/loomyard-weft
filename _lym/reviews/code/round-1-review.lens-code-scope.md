```yaml
lens: code-scope
outcome: reported
```

The task was to trace each change in the diff to the board entry's goal points (there are no `Added after Discussion` entries), using the code-scope lens.

**Per change:**
- **C1: slug fix.** `internal/fabriccore/removal.go`, `removal_test.go`, `internal/fabricengine/pairbranch.go`, `remove.go`, `broadflows_test.go` (commit ef111a22a). Traces to G1 (fabric-colleague-branch-slug). The fix asks origin for the slug's own names instead of the Goal's "Idea" of trusting a local or origin records branch. The Idea is a suggestion, not a requirement, and summary.md:24-27 explains why it could not work, so this is no finding. The `Root-Cause:` trailer is present.
- **C2: fabriccli flows.** Merges narrow tests into flows over shared hubs: addreconcile, pushsyncstatus, cli_test clone+reconcile, removelanding, requiredseams, hubpull, anchor, anchorqueue; deletes addflags, failedpushstatus, pushteardownlock, reconcile_anchor, syncstatus and the narrow tests in cleanupremove, hubmutation and mergescenario (commit 80dcd0746). Traces to G2.
- **C3: pairteardown flows.** handover, leftover, runread, removalseams, the teardown step; deletes cancelledrecord, leftoverhandedover, pullrequest (commit 0bb4bdb52). Traces to G6.
- **C4: commit bc26da501.** The runread dirty-board step restores the board file. Forced by C3: the step now shares a hub, and it does not change production code.
- **C5: commit 29575087f.** Rewraps comments in files C1–C3 already touch. Forced by C1–C3, since the comment lint applies to that new text.

**Per goal point:**
- **G1, slug fix:** built by C1.
- **G2, narrow fabriccli tests become broad flows:** built by C2.
- **G3, a rule whose corners need tests moves to a pure part with tier-0 rows:** C1's new rule lives in `fabriccore` with table rows in `TestRefuseRemoval` and `TestRemoval`. No fabriccli or pairteardown rule moved. Not every cut needs a move, so this is no finding.
- **G4, tier1 time measured with `--host local`, three runs before and three after:** partly built; see finding 2.
- **G5, `package_budget_exempt` row lowered or removed and reported to the orch:** not visibly built; see finding 1.
- **G6, the same cut for pairteardown:** built by C3 (and C4).

**Findings:**

1. **MEDIUM, scope.** Location: `_lym/landing/summary.md:79`. The fabriccli `package_budget_exempt` row (80 s) is neither named as removable nor reported to the orch.
   - The hub's gate.yaml line 81 holds `{package: .../internal/fabriccli, budget_sec: 80}`.
   - The summary says only "Both packages stay under the default per-package budget of 60 s". No commit message in the range carries the report the Goal asks for, and no `--expect-reply` post or report is evidenced.
   - The diff correctly leaves gate.yaml alone, because the Goal gives that edit to the orch.
   - Fix: report to the orch that the fabriccli row can be removed (after median 39.1 s), and add a line to the summary naming the row and the recommendation. pairteardown has no row.
   - Evidence: the board entry's Goal "Wanted" bullet 4; `_bolt/_lym/config/gate.yaml:81`; summary.md:65-79.

2. **LOW, scope.** Location: `_lym/landing/summary.md:67`. The measurement method is not the one G4 names.
   - The Goal asks for the package's `tier1` time with `--host local`, three runs before and three after, with at most one rerun.
   - The summary says "the package's integration tests with `-count=1`, on one machine". It names neither `tier1` through `lym gate test` nor `--host local`.
   - The before figures hold outliers (65.0 s for fabriccli, 39.5 s for pairteardown) under a load average of 18–35, and no rerun is stated.
   - Fix: re-measure with `lym gate test --tier 1 --host local` for each package, and state the command in the summary.
   - Evidence: the board entry's Goal "Wanted" bullet 3; summary.md:67-75.

Tool calls:
- One call: `git show --stat` of 29575087f and bc26da501, to see which files each late commit touches, which my context lacked, and a grep of the hub's gate.yaml for `package_budget_exempt`, to check whether fabriccli or pairteardown hold a row.

I created no throwaway repositories.
