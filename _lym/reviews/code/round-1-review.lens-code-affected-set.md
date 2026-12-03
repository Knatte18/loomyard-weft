```yaml
lens: code-affected-set
outcome: reported
```

Task: affected-set review of the diff (code-affected-set lens).

**Per change, the affected set found:**

1. **`configChangeNotice` stops naming `beam.account` and `beam.task_account` (`internal/landingshed/finalize.go`).**
   - Readers: the `ConfigChanges` seam in `internal/loomcli/landingdeps.go:320-324` and `internal/landingshed/deps.go:341`. The notice's wording is unchanged, so neither needs an edit. Covered.
   - Test: the row in `TestFinalize_ConfigChangeNotice` is updated. Its fixture now carries both account keys, its assertion still expects no notice, and the `autonomyAndMaxRuns` row keeps the autonomy skip pinned. Not loosened. Covered.
   - Docs: `internal/landingshed/doc.go` doesn't describe the notice's skipped keys. No stencil or doc describes the notice (grep). Covered.
   - Forced change: the pawl recipe runs Finalize (`docs/overview.md:912`), so a beam's own landing goes through this notice. The skip is needed: with the drop, the tip no longer has the keys while the base and parent still do. Covered.
2. **The `MarkBeam` seam now drops the forked account keys first (`internal/loomcli/pawlwiring.go`).**
   - Callers: the production `pawlDeps` caller is `internal/loomcli/wiring.go:1442`. `fabricengine.MarkBeam` has no other production caller.
   - Tests: the new integration test. No test asserts the records branch's commit count or that its last subject is `fabric: mark beam` (grep), so the extra commit breaks none. Covered.
   - Docs: the `pawlengine` doc and `deps.go`, the `pawlwiring.go` file header and `docs/reference/claude-accounts.md` are updated. `docs/overview.md:905`/`912` say only "Beam-Up marks it", which is still true. `docs/overview.md:529-535` and `internal/beamcli/doc.go:35` are not made wrong. Covered.
   - Rules:
     - PATTERN-config-layers: the write goes through `configengine.Unset`. Covered.
     - PATTERN-config-key-names: the error message uses `configengine.KeyName`, and comments spell `beam.account` and `beam.task_account` in full. Covered.
     - PATTERN-code-conventions, named constants: the commit subject literal is used once and never repeated. Covered.
     - PATTERN-fabric-boundary: git runs only through `fabricengine` (`CommitRecordsPaths`). Covered.
     - PATTERN-test-speed: one tier-1 `tiergate.Require`. Covered.
3. **The doc claim "a landing never carries either key to the parent" (`docs/reference/claude-accounts.md`).** `internal/fabriccore/merge.go:22` says "The weft is not a merge participant", and the comment kept in `finalize.go` says "Finalize never carries those files to the parent". Covered.
4. **Commit messages.** `ac3779f` carries a `Root-Cause:` trailer naming the defect: nothing dropped the forked keys. No `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed. No PATTERN changes are declared, so none has to land. Covered.

**Findings:**

- **LOW · consistency · `internal/pawlengine/doc.go:13-14`.** The package doc now describes the account drop, which `pawlengine` doesn't do: the drop lives in `loomcli`'s `MarkBeam` closure (`internal/loomcli/pawlwiring.go`, `dropForkedAccounts`). PATTERN-code-conventions says "a package's `doc.go` documents only that package" (`pattern/PATTERN-code-conventions.md:3`). The `MarkBeam` seam comment in `internal/pawlengine/deps.go:35` already states the seam's contract. Fix: drop the two added lines from `doc.go`, or reword them as the seam's contract and not behaviour of this package.

No other member of the affected set is left wrong.

Tool calls:
1. grep for autonomy and notice wording in docs and stencils, and for `configChangeNotice` readers: the manifest had no search for docs or tests of the notice.
2. grep for "per-worktree config" and "config notice" across Go and markdown: to find doc readers of the notice outside `finalize.go`.
3. grep of `landingshed/doc.go`, `pattern/PATTERN-code-conventions.md` and commit-subject constants in `loomcli`: the manifest read no pattern background file.
4. grep for tests asserting the `fabric: mark beam` subject or commit counts, and docs on a forked `beam.yaml`: to find readers of the records branch shape the extra commit changes.
5. Read of `docs/overview.md:522-536` and its Beam-Up lines: to check the overview's account and Beam-Up passages for staleness.

No throwaway repositories were created.
