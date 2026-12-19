```yaml
lens: code-affected-set
outcome: reported
```

**Lens: code-affected-set — per change, the set found, covered or not**

- **Deleted files `hubmutation_integration_test.go`, `weftskippush_integration_test.go`, `worktreeseam_integration_test.go`, `clonereinterpret_integration_test.go`; renamed tests `TestCommand_CloneAndReconcileOverAClonedHub` → `TestCommand_CloneFlow`, `TestCommand_PushStatusAndSyncStatusFlow` → `TestCommand_PushAndSyncFlow`; removed `TestCommand_CloneEngineRefusalReachesEnvelopeUnchanged`.**
  Set: no code, rule doc, PATTERN.md, pattern/ file, hubforge or testkit names them. Remaining references are only in measurement reports — `docs/benchmarks/test-suite-timing.md:314`, `docs/benchmarks/test-redundancy.md:560-565`, `docs/research/test-git-call-sources.md:197` (body table), and TSV/JSON data under `docs/research/speed/`, `docs/research/turns/`, `docs/research/loom/`. Those are measurement reports that record one run in time (prose's exemption), so going stale is not a defect. Covered.
- **`landedPairHub` registration and its `fabriccli-landed-pair` key removed; `landedPairSlug` moved to `removelanding_integration_test.go:31-32` as `hubforge.TemplatePairSlug`.**
  Set: every user is in `removelanding_integration_test.go`; `hubtemplates_integration_test.go` header updated to "the hub template". Covered.
- **`pushOriginOnlyWeftBranch` signature (dropped `slug`, `archiveTag`).**
  Set: all three callers in `adoptremote_integration_test.go` updated in the diff; no other caller. Covered.
- **`CloneAndWireFromLocalBares` lost its only test caller (clonereinterpret).**
  Set: production caller `internal/hardencli/cli.go:272` remains, so PATTERN-test-only-code still holds. Covered.
- **`pushSpawnedTargets` moved from weftskippush into `pushsyncstatus_integration_test.go`.**
  Set: callers are all in that file now. Covered.
- **`makeCLICloneWarpBare` now plants a `backend/CLAUDE.local.md` directory.**
  Set: only callers in `cli_test.go`; its doc comment states the new shape. Covered.
- **`testtiming:keep` annotation** stays on renamed `TestCommand_CloneFlow`; no tool keys on the old name outside measurement reports. Covered.
- **`docs/research` preamble and README index entry (PATTERN-research-preamble).**
  Set: both the preamble `outcome:` and the README entry carry the same new clause, consistent with each other. Covered.
- **Rule documents (PATTERN.md / pattern/).** No entry or background describes these test files; no declared PATTERN changes; no stencil changes. Covered (nothing to update).
- **Commit messages and departures.** The range's one commit (be820d1f8) carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer; its figures and drop list match the research doc text. Nothing for this lens beyond that.

**Findings:** none.

**Tool calls:**
1. Repo-wide grep for removed test/file/helper names — to find readers outside the diff.
2. Filter of that grep's persisted output for non-measurement-report hits — the output was too large to show inline.
3. Grep of `internal/fabriccli`, hubforge, testkit, PATTERN.md and pattern/ for stale prose about the merged scenarios or the landed-pair template.

No throwaway repositories created.
