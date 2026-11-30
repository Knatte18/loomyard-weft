```yaml
lens: code-affected-set
outcome: reported
```

The diff left two members of the affected set wrong: the help text of `lym drift capture` and of `lym drift defer`. The other members it changes are covered.

**Per change, the set found:**

- **`CheckMainCapture` admits Dependency-Await and widens its refusal text** (`internal/driftengine/checkmain.go`)
  - Readers and tests: `checkmain_test.go` rows are updated (covered). The capture child and a hand `lym drift capture` reach it through `gitFacts`, and the row's precheck reaches it through `pairMergeBase`; both are unchanged and read the merge record (covered).
  - The `lym drift capture` help text is not updated: `internal/driftcli/cli.go:95-96` still says the capture "runs at Drift-Baseline, or at a Drift-Await halt" (finding F1).
- **`deferAdmitted` and the `Defer` refusal admit a Dependency-Await capture halt** (`internal/driftengine/verbs.go`)
  - `verbs_test.go` rows are added (covered); the `Defer` doc comment is updated (covered).
  - The `lym drift defer` help text is not updated: `internal/driftcli/cli.go:336-337` lists "a Drift-Await halt, a Drift-Baseline capture halt, and a halt of Drift-Expect…", with no Dependency-Await (finding F1).
- **`startMainCapture` and `checkMainCaptureFacts` are moved out of `DriftBaseline`** (`baseline.go`)
  - Callers are `captureAgain` and `Recapture`, both in the diff; the Drift-Baseline tests are unchanged (covered).
- **New `Recapture`**: `driftengine` `doc.go` is updated, its only caller is `shedrecipe` `fillRealignSeams`, and `recapture_test.go` tests it (covered).
- **New tapestry key `tapestry.plan_ahead.realign_cap`**: `keys.go`, `tapestry.go` (struct, spec category, validation), `tapestry.yaml` and `tapestry_test.go` are updated, and `docs/overview.md` names it. No other doc site lists the plan_ahead keys: the sibling `snapshot_wait_min` appears only in code, yaml and tests. Covered.
- **Recipe row config `realign_cap_setting`**: `jacquard-recipe.yaml`, `blockrecipes_test.go`, `configRejectUnknown` in `entries_dependencyawait.go`, the `shedrecipe` `doc.go` and the `Env` doc in `recipe.go` are all updated (covered).
- **New fields and seams on `DependencyAwaitDeps`**: `envkit` `FullEnv`, the battencli `intentionallyNil`, the loomcli `wiring_seams_test` `intentionallyNil` and `aheadwiring.go` (`SnapshotsDir`, `AmendmentPath`, `LandingCommits`, `RecordRealign`) are all updated (covered).
- **New field `RealignedTitles` on `PlanAheadRecord`**: it is tolerant JSON. `TestParsePlanAhead` is updated. `pairteardown` `parkmark` rewrites the record through `UpdatePlanAhead` and keeps the field (covered).
- **New stencil `landing-template-ahead-align`**: the `stencils.go` embed, registry entry and `roleOpeningStencils` entry are added. `parentdirective_test.go` checks it against the opening-stencil rules, and the stencil carries both `{{.parent_directive}}` and `{{.edit_directive}}`. The shuttleparity seat table `buildAheadAlign` is added. Covered.
- **New fixer mode `FixerModeAheadAlign` and role `ahead-align`**: `fixer.go`, the `landingshed` `doc.go` and the shuttleparity seat are updated (covered). No role registry in `agentname` lists the landing roles; `fix-reviewer` is a bare constant in the same way.
- **New decision label `ahead-align` and `decisionInput.aheadAlign`**:
  - The `decisionVerb` doc and the `decisionEntries` doc are updated (covered).
  - The `--by` flag help (`decision.go:2215`) and the `decision add` line in `docs/overview.md:1277` still name parent/operator. That is right, because the label is refused on the flag.
  - No reflective test walks `decisionInput`. Covered.
- **`newDecisionDeps` extracted from `preRun`**: its callers are `preRun` and `recordAheadAlignEntries` (covered).
- **New `Fabric.LandingCommitsBetween`**:
  - Its one caller is `aheadwiring`.
  - The trailer value it keys on is the slug Finalize writes (`landingshed/finalize.go:177`), which matches the dependency slugs.
  - Tested at tier 1. Covered.
- **New `PlanGateFindings`**: its caller is `shedrecipe` `fillRealignSeams`, and `TestPlanGateFindings` tests it (covered).
- **Changed `NewDependencyAwait` contract and the loomshed `doc.go`**: the doc comments are updated (covered).
- **Commit messages**: the range carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers. The messages match the diff's content. Nothing to judge.
- **Declared PATTERN changes**: none are declared in the directive. Nothing to check.

**Findings**

- **F1**
  - Severity: LOW. Class: consistency.
  - Location: `internal/driftcli/cli.go:95-96` and `internal/driftcli/cli.go:336-337`.
  - Summary: the diff admits `lym drift capture` at a running Dependency-Await and at its capture halt, and `lym drift defer` at that capture halt (`checkmain.go:40`, `verbs.go` `deferAdmitted`). The operator-facing `Long` help of both verbs still lists only Drift-Baseline and Drift-Await. So the help contradicts the ways forward the new Dependency-Await capture halt names.
  - Evidence: `internal/driftcli/cli.go:96` reads "Drift-Baseline, or at a Drift-Await halt"; `internal/driftcli/cli.go:337` reads "Drift-Baseline capture halt, and a halt of Drift-Expect, the writer,".

Tool calls:
1. A grep for the old capture and defer wording, the sites naming the new key and its sibling, docs naming the decision labels, the fixer and stencil names in docs, and role registries. My context lacked whether anything outside the diff names these.
2. A grep of `docs/overview.md`, `orch-role.md`, specs and stencils for decision labels and capture-halt wording, plus `agentname` roles and the `roleOpeningStencils` consumers. My context lacked those doc and test sites.
3. A grep of `docs/overview.md` for the `decision add` and drift verbs, the `driftcli` help naming Drift-Baseline, and the `--by` flag help. My context lacked the verb help text.
4. A read of the `driftcli/cli.go` capture and defer help, `docs/overview.md:1270-1282` and the `driftengine` `doc.go` capture lines. This confirmed the stale help text found in call 3.
5. A grep for reflective tests over `decisionInput` and for specs naming the `--by` labels. My context lacked whether the new struct field breaks a field-walking test.
