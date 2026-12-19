```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced the existing code paths that write, reset or read what each decision introduces or changes.

**Paths traced, per decision**

- **D1/D2, refusal words moved to the core vs the external kits that use the engine API** (`shedfake` and `envkit` use `RunDeps`, `Geometry`, `MasterStarter`, `RunOptions`, `RunResult`, `StrandStopper`, `AuditEngines`, `RefMatcher`): survives, since the Constraints bullet keeps that API or changes the kits with it.
- **D3, tier0 `git_calls` read from `lym gate report --slug` after a whole-package tier0 call:**
  - a green-record carry (`runGreenAware` → `reportCarried`, run.go:700-748): **breaks** (finding 1);
  - the ratchet gate (`newRatchetPolicy` `on`, ratchet.go:81): survives, because a whole-package call has no filter or copies;
  - guard steps (`checkCosts` returns early, ratchet.go:221): survives, because the read takes the whole run's record.
- **D7, the `//lym:seam` marker** in `internal/websterengine/config_test.go:43` (`internal/websterengine#Config`), read by `loomshed`'s seam enforcement: survives, since D7 moves the marker to the test that now reflects over `Config`.
- **D8, the builder caps over `hubforge` and `gitkit` call sites:**
  - vs the kept wrapper boundary tests' `gitkit` calls in `package websterengine`: survives, because the cap is measured after the cut and counts them;
  - vs the tier2 and tier3 tests D6 keeps: survives for the same reason.
- **D9, tier1 `git_calls` before and after from `lym gate report --slug test-cut-webster`:**
  - slug filter (`reportKeeps`, report.go:177): survives;
  - `latest` keyed by package and tier, newest `Start` (report.go:328-331): survives with D9's start-time evidence;
  - green-record carry: **breaks** (finding 1; D9's evidence detects it, but the record gives no way to get a figure);
  - a parallel card of the same slug writing a newer tier1 cost: survives, because D9's start time and test count expose a mismatch.
- **D11, the `-pkg` splice:**
  - `spliceReport` rewrites the header and only the measured sections: survives;
  - `testcover.ScanKeeps` reads the `//testtiming:keep` directives of the kept files: survives;
  - tier1 tests under the tier0 selection get `ReasonSkipped` (`internal/testcover/verdict.go:12,112`): survives, so the record's "listed as skipped" claim holds.

**Findings**

1. **MEDIUM, design. Location: `_lym/discussion/decision-record.md#D3`, the fifth acceptance criterion, and `#D9`.**
   Summary: a carried `lym gate test` call writes no package cost, so the read "right after" it returns an older record, possibly from an earlier tree.
   - Evidence:
     - `runGreenAware` (`internal/gatecli/run.go:703-707`) returns `reportCarried` when the green record covers the unchanged tree.
     - `reportCarried` (run.go:743-748) writes a record with `Carried: true` and no `PackageCosts`.
     - `checkCosts` (`internal/gatecli/ratchet.go:219-234`) is the only writer of `PackageCosts`, and only for a run that executed.
     - `runReport` (`internal/gatecli/report.go:328-331`) therefore keeps the newest earlier costed record as `latest`.
   - Why it bites:
     - D3's tier0 call runs "on the final tree", which the gates have usually passed already, so it is likely carried, and criterion 5 names no evidence that the cost is that call's.
     - D9's after call on the change's tree, and its before call on a tree a green ancestor entry covers, can be carried too. D9's start-time and test-count evidence exposes the mismatch, but the record gives no way to get a real figure.
   - Fix:
     - Have D3's and D9's calls pass `--no-carry` (`lym gate test --help`: "run every tier of the call even where its last green run covers the unchanged tree"). It is a lym flag, not a test flag in `changesCost`'s `costFlags` (`internal/gatecli/emptytier.go:32`), so the ratchet stays on and costs are recorded.
     - Have D3 and criterion 5 also name the call's start time beside the tier0 figure, as D9 does.

Outside my lens: `internal/websterengine/auditseverity_test.go` (`package websterengine`, tier1) also calls `gitwrapNewScratchRepo`. D4 does not list it, so D4's claim that only the wrapper's boundary tests will call that helper after the cut is false.

Tool calls:
1. `internal/gatecli/run.go:695-760` and `:840-870`, to see whether a carried tier writes a cost record. The context showed only `reportCarried`'s call site.
2. The `//lym:seam` markers in the two packages, their readers elsewhere, and which `websterengine` symbols `shedfake` and `envkit` use. The context had neither the marker readers nor the kits' API use.

No throwaway repositories were created.
