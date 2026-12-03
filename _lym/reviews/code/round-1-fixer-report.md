---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The run profile and run settings are laid in as an in-memory local layer (new `configengine.Dirs.Local`) instead of a wrapper over the prime's lookup. The proposed wrapper still read the prime's untracked local files, which no task worktree reads, and never reached the model registry, so a task's `models` run settings were ignored."
  - id: F3
    disposition: fixed-differently
    reason: "`dependent` is `len(boardengine.NewDependencies(entries).Pending(task)) > 0`, not `len(task.DependsOn) > 0`. Ahead-Check launches nothing once every dependency has landed (`internal/loomshed/aheadcheck.go`, `Call` returns Done on no unlanded dependency), and the proposed test would cost every dependent run its rating. `Pending` is the rule the run's own wiring uses (`internal/loomcli/aheadwiring.go`, `aheadDependencies`)."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "No engine-name constant is exported or added. `shuttleengines.KeepsAccounts(engine)` asks the registry whether the resolved engine keeps accounts, so battencli names no provider. The resolved engine and model are read through `shuttleengine.NewModelChoice`, since `TestModelChoiceMappingRule` refuses any other read of a `modelspec.Resolved` field."
  - id: F7
    disposition: fixed-differently
    reason: "The driver is `childDriverFrom(prime seed, childDriverKind(dirs, recipe))` rather than `childDriverKind` alone: Seed-Child takes a `child_driver` the prime seed records over the resolved kind (`internal/battencli/wire.go`, `ChildDriver`). `childDriverKind(dirs, recipe)` reads `shed.driver_kind` over the layers of `dirs`, so with the run settings as the local layer it sees a task's own setting."
  - id: F8
    disposition: fixed
---

# Fixer report, code round 1

## Changes

- F1: `AdmitTaskStart` logs an unreadable first session and reserves with no kind or model. Doc comment and `docs/reference/claude-accounts.md` say so.
- F2: `firstSessionKindAndModel` calls `prepareRunSettings` and reads settings and the model registry with those documents as the local layer. The doc's sentence about run settings not counting is replaced.
- F3: `loomrecipe.FirstSessionOf` takes `dependent` and finds no session at the Ahead-Check row of a dependent run. `shedrecipe.EngineAheadCheck` is exported, and the comments are reworded.
- F4: an empty or non-string model-spec reserves no kind or model.
- F5: the undiscussed gate is answered by `board.DecisionRecord(slug)`. Checked: `shedrun.ResolveRunID` maps a worktree's own run to its worktree name, which for a task worktree is the slug, so this is the read the run's seam makes.
- F6: a model-spec of an engine that keeps no accounts reserves no kind or model.
- F7: an llm driver reserves no kind or model.
- F8: the discussion chair seat uses `loomengine.DiscussionModel`.
- Change description (`_lym/landing/summary.md`, edited and not committed): brought up to the new behaviour. `lym loom validate-description` passes.

- Comment repair: comment lines the round added in `internal/battencli/accountpick.go`, its integration test and `internal/loomrecipe/doc.go` are rewritten to one sentence per line, each under the line limit.

Commits: `b73c0276e` (F1 to F7), `657ba3376` (F8), `6ea55d66d` (self-check fixes), `10d5e813c` (comment repair, comments only).
`6ea55d66d` carries a `Loosened-Check` trailer: `envkit`'s `nilLegal` list gains `ConfigDirs.Local`.

### Tests changed and red-checked

Each row below ran and failed with the code it covers broken, and passes with it restored.

- `TestFirstSessionOf/DependentJacquardMayCheckAheadFirst`: with the Ahead-Check case disabled it found `Plan-Write`.
- `TestAdmitTaskStart_ReservesTheFirstSessionsKindAndModel`, now a table:
  - `acct-unreadable`: with the error returned, the admission failed on the unknown module.
  - `acct-no-writer`: with the empty-spec branch restored to the old one, reserved `Darn-Write` with no model.
  - `acct-codex`: with the engine check disabled, reserved `gpt-6.1-sol`.
  - `acct-llm-driver`: with the driver check disabled, reserved `Darn-Write` on `opus`.
  - `acct-no-record`: with the discussed flag answering, reserved `Plan-Write`.
  - `acct-dependent`: with the Ahead-Check case disabled, reserved `Plan-Write`.
  - `acct-settings`: with the run settings not laid in, reserved `opus`.
  - `acct-darn`, `acct-alias`: with `dirs.Local` unset, both reserved `haiku` from the prime's local file.

### Test run

After the comment repair, `lym gate test --tier 1` over `internal/battencli` and `internal/loomrecipe`: 1628 passed, none failed.

`lym gate test --tier 1` over the diff, on the content of `6ea55d66d`: 34102 passed, 172 skipped, 1 failed.
The failure is `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` (`cmd/lym`), naming `internal/fabricengine.createArchiveTag` at `internal/fabricengine/archive.go:111`.
This branch changes nothing under `internal/fabricengine` against its merge base `ee72e21c8`, and a search of `internal` finds no caller of that function.
I did not run the test at the merge base.

## Self-check

- fix-code-correctness, MEDIUM, the model registry ignored the run settings: fixed with an own change (the in-memory local layer).
- fix-code-correctness, LOW, the prime's local files counted: fixed with the same change.
- fix-code-correctness, LOW, `shed.driver_kind` read strictly: fixed, read through `childDriverKind`.
- fix-consistency, MEDIUM, the model registry ignored the run settings: fixed, as above.
- fix-consistency, MEDIUM, the prime's local files counted: fixed, as above.
- fix-consistency, LOW, "no setting names" wording untrue of Ahead-Check: fixed in the doc comments and the reference doc.
- fix-consistency, LOW, `shed.driver_kind` read strictly: fixed, as above.
- fix-consistency, LOW, stale `runsettings.go` header: fixed.
- fix-proposal, MEDIUM, F2's fallback read the prime's local layer: fixed, as above.
- fix-affected-set, MEDIUM, the model registry ignored the run settings: fixed, as above.

All four forks returned a report.
fix-proposal also noted, as unverified and not as a finding, that a task under a beam may take its tracked config from the beam's records branch rather than the prime's.
I did not check it.

## Disputed

None.

## Deferred

None.

## Rulings

None.
