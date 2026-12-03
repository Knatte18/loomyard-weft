---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/pairbranch.go:253
    summary: originOwnBranch reads origin in PairBranchOriginOnly mode, whose other-prefix scan raises an ambiguity error, so a remote removal of a pair under another machine's prefix is now refused when origin holds a second branch of the slug under another prefix.
    fix: "Replace the body of originOwnBranch in internal/fabricengine/pairbranch.go so it reads only the slug's own pair names and never FieldPairOtherPrefix: `reader := newSnapshotReader(l.HubPath, nil)`; `names := pairBranchNames(t.cfg, slug)`; `if name, err := firstOnOrigin(reader, l.WorktreePath(), names, func(name string) string { return name }); err != nil || name != \"\" { return name, err }`; `weftRoot, err := RecordsRepoRoot(l)`; `if err != nil { return \"\", fmt.Errorf(\"resolve weft repo root: %w\", err) }`; `return firstOnOrigin(reader, weftRoot, names, fabriclayout.RecordsBranchName)`. Every identifier used is in package fabricengine (pairbranch.go:18, :277, :110-114). Update its doc comment so it states that it lists no branch under another prefix. Extend no test unless a broad row is cheap: the fabriccore rows do not reach this read."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/remove.go:545
    summary: The removal probe RemoveRefusal runs with remote=false, so it skips the new own-origin read that a remote removal makes; pairteardown ends the pair's session after the probe passes, and the removal can then refuse with origin_unread, contrary to the comments at remove.go:102 and :544 that the two cannot drift.
    fix: "Give `Topology.RemoveRefusal` in internal/fabricengine/remove.go a `remote bool` parameter and pass it to `refuseRemoval(l, slug, force, remote, false)`. In internal/pairteardown/teardown.go, change the `refusal` field (line 133) to `func(slug string, force, remote bool) error`, have its closure (line 233) call `top.RemoveRefusal(prime, slug, force, remote)`, and pass `req.Remote` at the call site (line 345). Unverified: other callers of `RemoveRefusal` and test stand-ins that set `refusal` in internal/pairteardown's tests; grep for `RemoveRefusal(` and `refusal =` and update each to the new signature."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: _lym/landing/summary.md:79
    summary: The Goal asks for the package_budget_exempt row to be lowered or removed and reported to the orch, but nothing in the range carries that report; fabriccli's after median of 39.1 s is under the default 60 s budget while its row allows 80 s.
    fix: "For the run's parent: remove the `internal/fabriccli` entry (budget_sec 80) from the hub-wide `gate.package_budget_exempt`, applied by the hub orch from the prime worktree. The fork that read the hub's gate.yaml found that entry and no pairteardown entry. The fixer edits neither gate.yaml nor any message."
  - id: F4
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: _lym/landing/summary.md:67
    summary: The timings were not taken the way the Goal names, a tier1 run with --host local and at most one rerun, and they show internal/pairteardown twice as slow after the cut (median 5.8 s to 12.7 s), because its subtests now run one after another on shared hubs.
    fix: "For the run's parent: take three `lym gate test --tier 1 --host local` runs of `./internal/fabriccli` and `./internal/pairteardown` at the merge base fdc4b477508eac6532aff1aafc9fefc6160d88a2 and three at HEAD. Then rule whether pairteardown's slower time is acceptable, or whether its flows should keep independent hubs in parallel subtests. The fixer replaces the summary's Measurements table with those figures once they exist."
  - id: F5
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:83
    summary: The Merge danger section calls the door two-way, but the diff adds an origin delete, since a remote removal of a pair on a branch its own by suffix alone now deletes the slug's own code and records branches on origin through the follow-up job.
    fix: "In _lym/landing/summary.md, change the line `**Door:** two-way` to `**Door:** one-way`."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/fabriccli/cli_test.go:382
    summary: TestCommand_CloneWithoutIntoUsesTheResolvedCwd is a new narrow top-level test that the clone flow TestCommand_CloneAndReconcileOverAClonedHub could hold as one more step.
    fix: "Move the body of TestCommand_CloneWithoutIntoUsesTheResolvedCwd into a step `t.Run(\"CloneWithoutIntoUsesTheResolvedCwd\", ...)` of TestCommand_CloneAndReconcileOverAClonedHub in internal/fabriccli/cli_test.go, placed after the reconcile failure rows and keeping its own fixtures and caller cwd. Delete the top-level function and mention the step in the flow's doc comment. Unverified: that the merged test still fails once the no-into default is broken; the step's assertions are unchanged, so it should."
---

### [MEDIUM] The own-origin read fails on an ambiguous other-prefix listing

**Location:** `internal/fabricengine/pairbranch.go:253`

**Issue:** `originOwnBranch` calls `originPairBranch`, which runs `runPairBranch` in `PairBranchOriginOnly` mode. That mode reads `FieldPairOtherPrefix` once no own name is found (`internal/fabriccore/pairbranch.go:119-120`). `runPairBranch` returns an error when two other-prefix branches hold records on origin (`pairbranch.go:74-75`), and `originOwnBranch` returns that error before its name filter runs.

The legitimate `OwnBySuffix` case is a pair made under another machine's prefix. A colleague's branch of the same slug on origin, with its records branch, makes that pair's remote removal refuse as `origin_unread` with a misleading ambiguity text, where it went ahead before this diff. The own-name read needs only the task and records fields.

### [MEDIUM] The removal probe and a remote removal now make different reads

**Location:** `internal/fabricengine/remove.go:545`

**Issue:** `RemoveRefusal` calls `refuseRemoval(..., false, false)`. The new case at `internal/fabriccore/removal.go:170` asks `FieldPairOwnOrigin` only for a remote removal, so the probe never makes the read that can refuse.

`internal/pairteardown/teardown.go` runs the probe (line 345) before it ends the pair's session, then removes through `removeThrough`. A remote removal of an `OwnBySuffix` pair with origin unreachable, or with the ambiguity of F1, is refused after the session was ended. The comments at `remove.go:102` and `:544` state that this cannot happen.

### [MEDIUM] The budget-exempt row is not reported for removal

**Location:** `_lym/landing/summary.md:79`

**Issue:** The Goal's fourth Wanted bullet asks for the `package_budget_exempt` row to be lowered or removed, reported to the orch. The summary notes only that both packages stay under the default budget. No commit or record in the range carries the report, and the gate.yaml edit belongs to the orch.

### [MEDIUM] The timings do not follow the Goal's method, and pairteardown got slower

**Location:** `_lym/landing/summary.md:67`

**Issue:** The summary measured "the package's integration tests with `-count=1`". It names neither a `tier1` gate run nor `--host local`, and the before runs carry outliers under a load average of 18–35. pairteardown's median went from 5.8 s to 12.7 s.

The fixer cannot take the base figures without a build of another commit. Whether the slowdown stands is the parent's call.

### [LOW] The merge-danger door is called two-way for a change that adds an origin delete

**Location:** `_lym/landing/summary.md:83`

**Issue:** The slug fix makes `RemovalJob` emit a follow-up job with `DeleteTaskOnOrigin` and `DeleteWeftOnOrigin` for the slug's own name read from origin (`internal/fabriccore/removal.go:472-484`). Branches that a remote removal used to leave on origin are now deleted. The rubric files a two-way call on a diff that deletes data as a finding.

### [LOW] The no-into clone is a narrow test beside the clone flow

**Location:** `internal/fabriccli/cli_test.go:382`

**Issue:** The old `TestCommand_CloneDestination` table was split. Its `--into` row joined the clone flow, and its no-into row became a top-level function that the same flow could hold as a step.

## Rejected

- The `ClosePairPullRequest` check moved into the `!windows` file `removalseams_integration_test.go`, so it no longer runs on Windows. That is one non-critical case, the log text of a gone-worktree warning, and the rubric files no finding for a single case's coverage.
- The failed-archive flow's second push now names the run and asserts `ErrHandedOver` where it once asserted nil for an unnamed push. The unnamed prime push that hands the run over is still asserted by `APrimePushHandsTheTakenOverRunOverAndLandsTheOthersCommitsInOrder` (`handover_integration_test.go:634`), so no assertion is lost.
- The reconcile-failure rows now tolerate a missing landing config and make an empty fixture commit. This is set-up, not an assertion, and the `hub_config_detail` check is equivalent to the old one, since `wantErr` is never empty.
- Commit `bc26da501` repairs a test step this branch introduced. It is no product bug fix, and the slug fix's commit carries the `Root-Cause:` trailer the rubric asks for.
- The `RefuseRemoval` phase order: the new case is false for every pair not marked `OwnBySuffix`, so their refusals and phases are unchanged. An origin-phase read before the pre-lock merge probes already exists for a pair only origin holds.
