```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I checked what the diff's changed symbols, outputs and removed tests leave stale outside the changed lines.

**Per change, the set found and whether it is covered:**
- **`setMergeExit` → `writeMergeEnvelope` and `mergeInChecksInFlight`** (`merge_verbs.go`). The callers are the merge-in RunE and the merge RunE, and both are updated. No other reference to `setMergeExit` remains in code, docs or stencils; the repo-wide grep found none outside the review records. `doc.go` describes the merge envelope's behaviour, not the helper, so it is unaffected. Covered.
- **`runReconcile` → `hubConfigHeal`, `outcome` and `reconcileReport`** (`fabric.go`). The runReconcile doc comment is unchanged and still accurate: a commit or push failure fails the verb, a skipped heal does not, and a pair failure takes precedence. `hubConfigFailure`, `reconcileFailureLine` and `failedReconcilePairs` are unchanged and called the same way. No doc or stencil names the old `firstFailure`. Covered.
- **Removed test helpers and tests**: `writeFailingHook`, `abortParkedMerge`, `seedWebsterState`, `seedWeaverState`, `divergeCleanly`, `addPairWithLocalWarpBranch`, `requireOnOriginalBranches`, `TestCommand_WeftSiblingNonAnchoredCwdGetsTheWeftRefusal`, `TestCommand_PullHubFromATaskPair`, `TestRunHubPull_WaitsForAHeldParentLock`, and the reconcile and merge-in step names. No live code, doc, fixture or stencil references them. Only past study data names them:
  - `docs/research/speed/tier1-test-revision-2026-11-06/report.md:236,302`
  - `testmap-use-cases-2026-11-18/data/tests.tsv:1009`
  - the `redundancy-*-2026-11-16` json files

  These are measurement records, exempt from going stale. Covered.
- **Test file headers and doc comments the diff makes stale**: the `anchor`, `cleanhub`, `hubmutation`, `hubpull`, `mergescenario` and `worktreeseam` headers, plus the docs of `TestCommand_CloneAndReconcileOverAClonedHub` and `TestCommand_AdoptRemoteWeftScenario`. Each one the diff touches is updated. The `worktreeseam` header has no mention of the healthy clone, so it needed no change. Covered.
- **`//testtiming:keep` on `TestCommand_CloneAndReconcileOverAClonedHub`**: its reason ("the profiles template base tracked again after a reconcile") still holds after the edit. Covered.
- **The `docs/research` README index entry and the report preamble outcome**: the index outcome opens with `open`, which matches the report's `status: open`, as `PATTERN-research-preamble` requires (`pattern/PATTERN-research-preamble.md:15,28`). The task slug `ts-fabriccli` follows the index's own convention of citing slugs in outcomes, for example `driver-settles-stops` at `docs/research/README.md:47`. The repository holds those slugs as its own subject, so this is not a tooling-name finding. Covered.
- **PATTERN entries**: the directive declares no PATTERN changes, so nothing is due. `PATTERN-test-speed`'s tier0 rules (no spawn, no hubforge, no gitkit) hold for `verbdecisions_test.go`, which uses only `t.TempDir`, `os` and engine state savers. Covered.
- **Commit trailers**: no commit in the range carries `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:`.

**Findings:**

1. **MEDIUM, consistency** — `internal/fabriccli` commit `4ae4155d5`'s message. It says "The reconcile failure rows, the reconcile heal rows and the merge-in warning steps go, since the tier0 tests of the verb decisions cover them." The removed `Reconcile_UnreachableBoardRemoteSkipsTheHeal` step asserted three things:
   - `hub_config_detail` is carried on the error envelope when the strict config load fails after a skipped heal. That is the `healFields` path at `internal/fabriccli/fabric.go:734-748`.
   - The exit is non-zero.
   - The configs stay absent.

   `reconcileReport`'s tier0 rows never reach the `healFields` path, and no other test asserts `hub_config_detail`; the grep found it only in `fabric.go` and `verbdecisions_test.go`. No `Loosened-Check:` trailer names the removal.
   - Evidence: `005-internal-fabriccli-part2.diff` lines 193-234 (the removed step); `verbdecisions_test.go:76-81` (the tier0 skip row covers `reconcileReport` only).

2. **NIT, consistency** — `internal/fabriccli/fabric.go`, `reconcileReport` doc comment. The paragraph moved from an inline comment into the doc comment and now leans on another symbol: "Every pair Error that Topology.Reconcile sets is a genuine failure". A doc comment should state its contract without depending on another named symbol.
   - Evidence: `003-internal-fabriccli-part1.diff:508-516`.

No throwaway repositories were created.

Tool calls:
1. Grepped the repo for the removed symbol and test names, and read the `worktreeseam` header, the `doc.go` merge and reconcile lines and the `PATTERN-research-preamble` outcome rules. My context had not searched for stale references outside the package or read those files.
