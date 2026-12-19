```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer proposals the fixer carried out (F1–F5) and find concrete cases where they are wrong or break other parts of the artifact.

1. MEDIUM. D4's new exemption covers too much: the changed D4 text keeps "`gitwrap_test.go` and `gitwrap_unix_test.go` … the git wrapper's boundary tests" whole, and the changed D4 criterion exempts their builder. That conflicts with D2 and D7.
   Evidence: the header of `internal/websterengine/gitwrap_test.go` says it exercises "headSHA, dirty, otherWorktrees, reconcileReportHead and refuseMidMerge".
   D2 moves "report-head reconcile (equal, fast-forward over accepted merges, refuse)" and "mid-merge refusal" into `webstercore`, and D7 deletes a test once a row covers its rule.
   So whole-file exemption keeps rule tests D7 would delete. The exemption should cover only the wrapper's I/O probes (headSHA, dirty, otherWorktrees), and the file's reconcile and mid-merge tests should follow D7.
   F3's proposal also says nothing about the other callers of `gitwrapNewScratchRepo`: `suspect_test.go:31` and `:523`, and `verifygate_integration_test.go`, which reuses gitwrap_test.go's merge helpers. Their fate after the cut is left open.

2. MEDIUM. The tier0 `git_calls` check that D3 and criterion 5 name cannot be read today, and no step produces it. The changed D3 text says each package's tier0 `git_calls` "in `lym gate report --slug test-cut-webster`'s `package_costs` stays 0, as both packages' tier0 rows show today".
   Evidence: `lym gate report --slug test-cut-webster` today shows only tier2 baselines for both packages and no tier0 `latest` row. The 0 figures appear only in the unscoped report, from septim runs at 15:22 and 14:29 by other slugs.
   This is the same unscoped-read problem F4 fixed in D9, carried into D3. No decision prescribes a whole-package tier0 run whose cost the slug read would show. The fix should name that run, as D9 does for tier1, or drop "as … show today".

3. LOW. F2's proposal drops the "gate-fixer closures" exemption but never classifies those closures. The changed D3 lists the scripted master and the `verify`, `readLog` and `changedPaths` seams as stand-ins kept as standing fakes, and does not mention the gate-fixer closures.
   Evidence: `docs/research/no-fake-other-modules/webster-shed.md:62` lists `fakeFixer` and `fixerScript` (`run_fixture_test.go`) as stand-ins for `gatefixer`, replaced by "`gatefixer.NewStrandFixer` over the real runner".
   The new criterion's "no new test uses …" list leaves them out, so a new test could still use them without breaking the criterion.

No throwaway repositories created.
Calls:
- `lym gate report --slug test-cut-webster` and the unscoped `lym gate report`, plus a grep of webster-shed.md for fixer stand-ins, all in one Bash call: my context had neither the slug-scoped tier0 rows nor the inventory's fixer rows.
