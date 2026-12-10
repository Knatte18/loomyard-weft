```yaml
lens: code-affected-set
outcome: reported
```

My lens is code-affected-set: what the diff's changes force outside the lines it touches. I found two BLOCKING findings, four MEDIUM and one LOW.

**Affected set, per change**

- **The prime loses its worktree layer** (`configengine.Dirs.Prime`, `LayerFile`, `fabricengine.ConfigDirs`).
  - Updated: configcli's `selectedLayer` and `engineDirs`, `hubgeom.OwnSettingDirs`, `dobbyengine` `TaskSettingPlace.ownDirs`, `reviewbudget.Route` (its tests now expect `--layer default`), and the fixtures in the claudecli, beamcli, loomcli, reedcli, slackcli, webstercli, hubgeom and battencli tests.
  - Not updated: `hardencli.commitSandboxConfig` (cli.go:293); the way forward in `WorktreeError.Error` (hubreconcile.go:112); the Dirs builders without Prime at configsync.go:231, heddleengine/render.go:99 and :389, and fabriccli/clone.go:106; the `hubforge.SeedConfig` helper and the tests that call it and read the seed from the prime.
- **The Bolt `beam.yaml` now takes per-task keys** (`DefaultDenied` removed).
  - Updated: configcli's set and edit paths, configsync's `sparseSeed`, the configreg row, the dobbyengine and configcli docs, and the PATTERN-config-layers background.
  - Not updated: the per-task check loop in `dobbyengine.LoadConfig` still skips default-layer values (config.go:313–316). The comment on `ReinterpretPullRequestMergeIn` (reinterpret.go:103) still names a check that was deleted.
- **`OwnTaskAccount` and `OwnAccountFile` now take `configengine.Dirs`.** Every caller is updated (claudecli/placeaccount.go, loomcli/pawlwiring.go:300, loomcli/recordsfamily_beam_test.go). Covered.
- **New `Fabric.RecordsUncommittedFiles`.** `RecordsFileUncommitted` delegates to it and `foldPrimeConfig` uses it. Covered.
- **Fold commit subject (`PrimeFoldCommitSubjectPrefix`) and fold notice line.** Asserted through `primeFoldCommits` and `foldNotice` in the hubreconcile tests. Covered.
- **PATTERN.md and pattern/.** The directive declares no PATTERN changes, so nothing is owed. The config-layers background is updated, and the PATTERN.md one-line summary is still accurate. Covered.
- **Commit messages.** No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers. Nothing to judge.

**Findings**

1. **BLOCKING · design · internal/hardencli/cli.go:293**
   - `commitSandboxConfig` still writes `configengine.LayerWorktree` through `fabricengine.ConfigDirs(prime)`.
   - A sandbox hub built by `CloneAndWireFromLocalOrigin` has a Bolt checkout and its prime is the main worktree, so `Prime` is now true.
   - `LayerFile` then refuses the worktree layer (layers.go:197), and `configengine.Set` fails in `layerPath` with "the worktree layer of the loom config does not apply here" (set.go:29). The sandbox setup in `lym harden` breaks.
   - Fix: write `LayerDefault` and commit the Bolt file, or, if the override must stay in the sandbox hub, place it the way the new stack reads it.
2. **BLOCKING · design · internal/dobbyengine/config.go:313–316**
   - `LoadConfig` still skips the per-task check for any key whose origin is `LayerDefault`. That rule assumed the Bolt `beam.yaml` decided no task. The diff reverses that, since the Bolt file is now P0's, but leaves the skip in place. It only deleted the dobbyengine doc line that described it (009-internal-dobbyengine.diff, doc.go hunk).
   - Result: in the prime, `lym config beam --set autonomy=maybe` is accepted. Both `validateHubFile` (hubwide.go:375) and `checkHubModule` → `checkLoad(dobbyengine.LoadConfig)` with `Dirs{Board}` skip the check. Every task's lookup then refuses the committed value.
   - The deleted `HubDefaultSetting.Refused` report, which flagged such values, has no replacement.
3. **MEDIUM · design · internal/hubreconcile/hubreconcile.go:112**
   - For a failed reconcile of a prime worktree file (a held, uncommitted file that does not parse), the way forward is still `fix &lt;file&gt; (or run "lym config &lt;module&gt;" on it)`.
   - In the prime, that command now addresses the Bolt file, and `--layer worktree` is refused (hubwide.go:134). The named way forward never touches the failing file.
4. **MEDIUM · design · internal/orchcli/smoke_cycle_test.go:202, internal/orchcli/smoke_live_test.go:90, internal/hubforge/seed.go:34**
   - These tier-3 smoke tests use `hubforge.SeedConfig` to seed orch, reed and shuttle config into the prime's weft, and the orch runs in the prime.
   - The prime no longer stacks that file, so the seeded `smokeOrchConfig` thresholds are not what the orch loads unless a walk folds them first. Their premise, "the manual cycle stays the only trigger", is no longer guaranteed.
   - `hubforge.SeedConfig`'s doc still presents the prime's weft as where config goes. Its callers in loomcli (smoke_helpers_test.go:98 and :133, integration_parkedresume_test.go:48) and fabriccli (addreconcile_integration_test.go:87) also need checking against the new stack.
   - The diff moved other fixtures to the Bolt checkout (`seedBoltConfig`, `seedBoltReedConfig`) but left these.
5. **MEDIUM · consistency · internal/configsync/configsync.go:231, internal/heddleengine/render.go:99 and :389, internal/fabriccli/clone.go:106**
   - These build `configengine.Dirs{Anchor, Board}` without `Prime`, so in the prime they still stack the prime's worktree file.
   - A prime file the fold holds back (uncommitted) still feeds heddle's derived layer and `WiredNames`, while every load through `ConfigDirs` ignores it.
   - This is one method gap, not one defect per site: `Prime` is set only in `fabricengine.ConfigDirs`, and these builders sit outside it.
6. **LOW · consistency · internal/dobbyengine/reinterpret.go:103**
   - The comment says "A merge-in in the hub file is reported by the hub reconcile's check of the per-task values that file holds."
   - That check (`HubDefaultSettings` and `moveBeamDefaultsToPrime`) is deleted by this diff, and `renamePrimeBeamValues` does not handle merge-in, which has no replacement value. A folded merge-in is now reported by nothing.

**Tool calls**
- Grep for stale prime-config wording, the PATTERN.md entry, stencils and `SeedConfig` callers: the context lacked the full set of callers and docs.
- Read the `SeedConfig` definitions and the loomcli, orchcli and fabriccli call sites: needed to judge whether those callers' seeds still reach the prime.
- Read hubforge/seed.go, the orchcli smoke callers and their tiers: the context lacked the helper's doc and the tier each caller runs at.

No throwaway repositories created.
