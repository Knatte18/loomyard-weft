```yaml
lens: forced-edits
outcome: reported
```

Forced-edits review of the plan: what each card's change breaks outside the members it lists.

**BLOCKING — Card 4 (D1/D6): two shedcli tests depend on a bare `discussion` scalar in `loom.yaml` failing the load, and no card lists them.**
- Both write `discussion: "::not-a-valid-modelspec::"` into `loom.yaml` to force an Arm-level refusal:
  - `internal/shedcli#TestArmFromSeed_RefusalPrecedence` at `internal/shedcli/cli_test.go:391`.
  - `internal/shedcli#parityLightweightWiringStatusSucceedsWhenRunRefuses` at `internal/shedcli/parity_test.go:374`.
- Card 4 drops the bare `discussion` entry from `loomMovedKeys` and the `discussion:` block from `template.yaml`. The value then becomes an unknown key that only warns (`warnUnknownKeys`), so the load passes and both tests lose their refusal.
- Fix: list both on Card 4 and switch the broken value to another `loom` model key, for example `driver: "::not-a-valid-modelspec::"`.

**BLOCKING — Card 4 (registry): `internal/testkit/envkit#TestFullEnv_FillsEverySeam` still asks the unregistered module.**
- `internal/testkit/envkit/envkit_test.go:73` calls `TemplateSetting("tapestry", "plan.auto_accept")`.
- Card 4 unregisters `tapestry` and lists `internal/testkit/envkit#FullEnv`, but not this test.
- Fix: add the test glyph to Card 4 and name `jacquard`.

**MEDIUM — Card 4 (D1): `LoadConfig` now needs a `motif` base, but the card lists only some fixtures that load `loom` without one.**
- `LoadConfig` now calls `LoadMotifConfig` strictly. Any stack with a `loom.yaml` base and no `motif.yaml` base is then refused with "config file … motif.yaml not found".
- Card 4 lists `seedLoomConfig`, `hubLocation`, `seedLoomConfigWithKeys`, `newParityFixture` and `fastDeadlineLoomConfig`. It does not list:
  - `internal/beamcli/dobbydeps_integration_test.go`: 7 calls reach `CodeReviewCaps`/`LoadConfig`, with `loom.yaml` committed at `:844` and `:860`.
  - `internal/loomcli/riskbudget_integration_test.go`: 5 calls.
  - `internal/loomcli/wiring_darn_test.go`: 14 wire calls beyond `TestWire_DarnRecipe`, for example `TestWire_DriftExpectPlanReading`.
  - `internal/burlercli/wiring_test.go`: 14 calls.
  - `internal/webstercli/wiring_test.go`: 17 calls.
- The Intent claims every reader "reads the motif values with no change of its own", but never says which fixtures seed `motif.yaml`.
- Fix: name the fixtures, or have `LoadConfig` treat an absent `motif` base the way an absent `jacquard` file is treated (only when a Discussion row runs), and record that choice.

**MEDIUM — Card 4: `loomCLI.loomReviewBudget`'s template fallback loses the Discussion budget.**
- The fallback at `internal/loomcli/arm.go` (in `loomReviewBudget`) unmarshals `loomengine.ConfigTemplate()` into `Config` and applies only the tapestry template.
- Card 4 gives `Config.Discussion` the tag `yaml:"-"` and moves the block to `motif.yaml`. The fallback's Discussion soft cap then becomes nil and silently reports `loom.review.max_bounces` instead of the template's `discussion.max_bounces: 2`.
- Card 4 lists `loomReviewBudget` but its Intent only re-points `LoadTapestryConfig`.
- Fix: state that the fallback also unmarshals `MotifConfigTemplate()` into `Config.Discussion`.

**MEDIUM — Card 5 (D5): `internal/boardcli#stepRunSettings` asserts the "closed key" refusal of `loom.discussion.advisors`.**
- The row is at `internal/boardcli/verbs_test.go:1242`: `{"loom":{"discussion":{"advisors":…}}}`.
- Card 5 makes `PrepareRunSettings` refuse it first as moved ("run setting loom.discussion… was moved to motif.discussion…"), so the "closed key" wording that row asserts no longer appears. No card lists this helper.
- Fix: list it on Card 5. The row then either asserts the moved refusal or names `motif` to keep testing the guard category.

**LOW — Card 4: `internal/configsync#TestReconcileHubWideAt_SeedOnlyFileFollowsItsTemplate` is unlisted.**
- It reconciles `testdata/profiles-flat.yaml` against `runprofile.ConfigTemplate()` (`internal/configsync/configsync_test.go:873`).
- Card 4 rewrites that template to `motif:`/`jacquard:` blocks and adds the cross-module block move, but does not list the test. Its `wantContains`/`wantRewritten` expectations, written against the old template's block text, are unverified.
- Fix: list it on Card 4.

**LOW — Card 6: the `configsync.go` file comment goes stale.**
- Lines 16-17 of `internal/configsync/configsync.go` still say only "a module's move table" moves keys.
- Card 6 changes `ReconcileAll` and `ReconcileHubWideAt` to run a cross-module pass first, but does not list the file comment.

**LOW — Card 6/8: a pass failure under the retired module names a module the CLI now refuses.**
- A failure inside `moveAcrossModules` on `tapestry.yaml` becomes a `*FileError{Module: "tapestry"}`.
- `worktreeErrorFor` (`internal/hubreconcile/walk.go`) carries that module into `WorktreeError`, whose way forward names the module's editor. That would be `lym config tapestry`, which Card 7 refuses.
- No card makes the way forward name the owning module or the file alone.

**LOW — Card 4: a comment still names an old key.**
- `internal/loomcli/smoke_helpers_test.go:127` says "loom.discussion.timeout_min", and no card lists it.

Calls made:
1. Grep of test hits mapped to their enclosing functions, to find unlisted tests that name old keys. The pre-read listed lines but not functions.
2. awk scan of the remaining test files for config-key fixtures (`discussion:` scalars, `"tapestry"` module use). The pre-read did not cover these files.
3. `lym quarry resolve` of the plan's existing glyphs, plus the configengine test package clause and `registration_test.go`'s declarer rule, to confirm the glyph spellings and whether the new module needs a registration.
4. Grep of test files that seed `loom` config or call `LoadConfig`/`wire`, to size the new strict motif-base requirement. The pre-read had only the 7 direct `LoadConfig` test callers.
5. Grep of the fixture seeding in those files and of `hubforge`'s template build, to see which fixtures seed `loom.yaml` alone.
6. The `yamlengine` move test package clause, the `shedcli` fixture context, the `envkit` test body and the `configsync` test lines, to confirm the blocking findings' evidence.
