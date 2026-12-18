```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff, I listed what reads or describes it and checked whether that set is still right.

**Per change, the set and whether it's covered**

- **battencli `beamOnlyHub` registration**
  - Copiers: `beamfork_integration_test.go:86` and `startguard_integration_test.go:65`. Covered.
  - The file header of `hubtemplates_integration_test.go` (line 2) says a copier "starts with its pairs made and pushed". That is now wrong for `beamOnlyHub`, whose `b` is SkipPush. Finding 3.
  - beamfork takes its copy before `boardkit.InstallReplay`, as `pattern/PATTERN-test-isolation.md` asks. Covered.
- **battencli `taskHubSlug` and `taskHub` copiers** (lifecycle steps, `onOwnTaskHub`, the records step, startguard park)
  - No leftover strings assert the old slugs; I searched for `parked-task`, `own-beam` and `batten-command-*`. Covered.
  - The `newCommandRowFixture` doc no longer claims the cleanup. Covered.
  - The `TestBattenIntegration_Rows` doc matches the `sharedHub` field. Covered.
  - `stepRunRowCommand_ReportsATimeoutAndAnExitCode` is in a group without `sharedHub`, so it gets a nil hub. It never reads `h`. Covered.
- **beamcli `beamHub`, `beamRunHub`, `taskHub` and the `export_test.go` exports**
  - Copiers are all listed in context.
  - The `export_test.go` file header (line 1) still describes only the creel daemon helper. It now also exports `BeamHub` and `TaskHub`. Finding 4.
  - The copies that follow `boardkit.InstallReplay` break the PATTERN-test-isolation hub-fixtures rule. Finding 1.
- **boardengine `reconcileTaskHub`, `reconcileTaskFinishedHub`, `pushedPairHub`, `publishReconcilePairs`, and `addPushedPair` → `pushedPairOf`**
  - No reference to `addPushedPair` or the old slugs is left. Covered.
  - The pushreplay file header was updated. Covered.
  - The `TestPush_BoardReplay` doc (pushreplay:102-103) still holds. Covered.
  - The copies follow `InstallReplay`. Finding 2.
  - The `pushedPairHub` build runs `PushPairAnchored`. On a freshly pushed pair, its replay-dependent paths are not reached: `goneEntryEnded` (`pushclassified.go:798-820`) runs only when a branch is gone from origin, and replay runs only on a rejection. So the build's result does not depend on the registration, and I raise no finding on the build itself.
- **fabriccli `beamHub`, `beamPairSlug`, `newAnchorCLIBeamHub`, `trackSubOnPrime`**
  - Copiers: `anchor_integration_test.go:278` and `hubpull_integration_test.go:94`. Covered.
  - No `"helm"` is left. Covered.
  - The `TestCommand_Anchor` doc still matches. Covered.
  - No `InstallReplay` sits in either copier. Covered.
- **docs/research outcome**
  - The preamble and the index entry agree, and the `git-lookups-in-process` item is kept.
  - `PATTERN-research-preamble` is satisfied. Covered.
- **Commit messages**: no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers are present or needed.
- **Declared PATTERN changes**: none are declared, and the diff doesn't touch `PATTERN.md`. Covered.

**Findings**

1. **BLOCKING, design.** `internal/beamcli/create_integration_test.go:28-29`
   - The changed copy runs after `boardkit.InstallReplay(t)`, which breaks PATTERN-test-isolation: "A test that installs a process-global seam takes its copies before installing it" (`pattern/PATTERN-test-isolation.md`, Hub fixtures).
   - Same order at:
     - `deps_integration_test.go:96-97`, `:232-233` and `:269-270`
     - `land_integration_test.go:28-29`
     - `rootdrive_integration_test.go:31-32`
     - `status_integration_test.go:37-38`
     - `dobbydeps_integration_test.go:712-713` (`landingHub`)
   - The same diff fixed exactly this order in battencli's `beamfork_integration_test.go:86-87`.
   - Fix: move each `CopyRegistered` above its `InstallReplay`.
2. **BLOCKING, design.** `internal/boardengine/pushreplay_integration_test.go:107`
   - `TestPush_BoardReplay` installs the replay at line 107, then its subtests copy the new templates at lines 116, 231, 270, 307, 341, 361 and 390.
   - `TestReconcileOrigin_OwnedElsewhere` installs at `originreconcile_integration_test.go:496`, then copies at lines 553, 608, 624, 668 and 697.
   - Same PATTERN-test-isolation rule as finding 1.
   - Fix: take each copy before the install, or move the install after the copies, in every subtest that copies.
3. **LOW, consistency.** `internal/battencli/hubtemplates_integration_test.go:2`
   - The header says every copier starts with its pairs "made and pushed". The new `beamOnlyHub` holds the unpushed beam `b` (lines 46-49).
   - Fix: drop "and pushed".
4. **LOW, consistency.** `internal/beamcli/export_test.go:1`
   - The header says the file exposes the in-process creel daemon helper. It now also exports the `BeamHub` and `TaskHub` registrations (lines 5-9).
   - Fix: widen the header.

I created no throwaway repositories.

**Tool calls**

1. Searched fabricengine for the replayer registry and the `PushPairAnchored` path, plus leftover old-slug strings across the four packages, plus the `TestPush_BoardReplay` doc. Context lacked whether a pair push reaches the Bolt replay, and any stale references.
2. Grepped `pushanchored.go` and read `boltreplay.go:95-120`. Context lacked how the push reads ended entries and the registry.
3. Read the `runLedger` call sites and `pushanchored.go:180-330`. Context lacked whether the priming push reaches the ledger.
4. Read `pushclassified.go:798-822`. Context lacked the condition that guards `runLedger` in `goneEntryEnded`.
5. Read `originreconcile_integration_test.go:480-500` and `dobbydeps_integration_test.go:700-713`. Context lacked which test holds the `InstallReplay` at line 496 and at line 712.
