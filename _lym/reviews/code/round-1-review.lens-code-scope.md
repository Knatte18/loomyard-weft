```yaml
lens: code-scope
outcome: reported
```

Lens code-scope: tracing each change in the diff to the board entry's goal points, and each goal point to the changes that build it.

**Per change → the goal point it traces to**
- C1. `greenEntry.Run`, plus `recordPass` taking `log`, `runEnd.log` set in `report`, and `inertCarry.run` in `recordInertCarried` (internal/gatecli/green.go, run.go). Traces to Change 2, "reports it as reused, naming the earlier run".
- C2. `covered` and `newestWholeAncestor` now return entries; the `diffBaseGroups` caller in scope.go is adjusted. Forced by C1.
- C3. `greenPlan.reusedFrom`, `reusedLine`, `reportCarried(run, reusedFrom)` and `RunRecord.ReusedFrom` (gateslot/runlog.go). Traces to Change 2.
- C4. `greenRun.reuses` excludes `gateslot.BilledTier` (=3) and manual tiers. Traces to Bounds 2, "Tier3 and manual tiers are out".
- C5. `GateKey.Reuse` and `Reuses()`, `openGreen(..., gate)` setting `noReuse`, and the template.yaml comment. Traces to Change 3, "a gate key that opts out takes no reuse". The choice that an opted-out call still records its passes is an implementation detail inside that point, not new scope.
- C6. doc.go paragraph and the new pattern/PATTERN-gate-slot.md "Gate carry" lines. Forced by C1, C3, C4 and C5 (rule and package docs made stale).
- C7. green_test.go rows, green_integration_test.go and slotwait_test.go call-site updates, and the test_integration_test.go `reused_from` assertion plus the new billed/manual/reuse-false case. Forced by C1–C5.
- C8. Commit d651ae0, the comment rewrap. Forced by the comment lint over C1–C6.

No change in the diff lacks a goal point.

**Per goal point → the changes that build it**
- Change 1 (record keyed by tree, clean tracked tree, tier, target set, command and env): no change. It predates the diff in `tierFingerprint`, `greenEntry` and `openGreen`'s `DirtyPaths` check; the diff only adds `Run` to the entry.
- Change 2 (skip on a match, report as reused, name the earlier run): C1, C2, C3. Built only in part; see finding 1.
- Change 3 (dirty worktree, any untracked file a test could read, changed gate config, opt-out key → no reuse): C5 for the opt-out. Dirty worktree and changed config predate the diff. The untracked-file part is not built; see finding 2.
- Change 4 (`lym gate report` counts reused tiers apart): no change. It relies on the existing `carried` count; see finding 3.
- Change 5 (Finalize's post-merge gate reuses only on the gated merged tree; batch gate only on an exact match): no change. It relies on the tree key; see finding 4.
- Bounds 1 (failed or abandoned never reused): no change; predates the diff (`end.code == 0 && !end.halt` before `recordPass`).
- Bounds 2 (Tier3 and manual out): C4.
- Bounds 3 (no cross-machine reuse): no change; the record is in the per-worktree gate dir. C6 documents it.
- The record has no `Added after Discussion` entries.

**Findings**

1. MEDIUM · scope · internal/gatecli/green.go:404 (`subtract`, `case len(remainder) == 0:`)
   When package entries under the go scoper empty an invocation, the tier is carried but no run is named. Nothing is appended to `plan.reusedFrom`, so `reportCarried` writes no `reused_from` and prints no stderr line (run.go `if len(reusedFrom) > 0`). That misses Change 2's "naming the earlier run".
   The same happens in a tier with several invocations where some are emptied this way: only the whole-entry invocations are named. The cause is that `covered` returns only the package union, not the entries' `Run`, at green.go:191-201.
   The test row "a package entry naming every target carries under the go scoper" (green_test.go, wantReused nil) pins the gap.
   Evidence: green.go:378-389, 401-404; run.go `reportCarried`.

2. MEDIUM · scope · internal/gatecli/green.go:297-306 (`openGreen`)
   Change 3 asks that "any untracked file a test could read" takes no reuse. The cleanliness check is `verifytree.DirtyPaths`, which is `git status --porcelain -z` (internal/verifytree/verify.go:298-304) and omits ignored files, so an ignored file a test reads never blocks reuse.
   The diff builds nothing for this point. summary.md narrows it to "an untracked non-ignored file … already took no reuse" with no recorded amendment.

3. MEDIUM · scope · internal/gatecli/report.go:156 (`runReport`)
   Change 4 asks that reused tiers be counted apart. Only fully carried records (`record.Carried`) go to `carried`. A tier the record held green in part, where the go scoper subtracted packages and the remainder ran, writes an ordinary record and is counted in `tier_runs`. It carries no reuse marker at all, since `reusedFrom` and `ReusedFrom` exist only on the fully carried path.
   The summary's claim that the column "now counts every reused tier" does not hold for partly reused tiers. The diff makes no report change.

4. LOW · scope · internal/gatecli/green.go:383-388, 423-439 (`carriesOverInert` path in `subtract`)
   Change 5 says Finalize's post-merge gate and the batch gate reuse "only an exact match". The inert-history carry still reuses an ancestor's whole pass on a different tree for any key, the `finalize` and `batch` keys included, whenever `gate.inert_paths` is set. The diff keeps that path for every key (summary.md: "stays as it was").
   This is LOW because `inert_paths` defaults to `[]` (internal/gateslot/template.yaml:53), so the default hub never takes this path.

Tool calls:
- grep for `inert_paths` in the yaml files and the template: my context did not show whether the inert-history carry is on by default, which sets finding 4's severity.
