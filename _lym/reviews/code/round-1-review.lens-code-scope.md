```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. Map each change in the diff to a goal point of the decision record, and each goal point to the changes that build it.

**Goal points.** The answer key is a decision record alone. These come from the Goal's Delivers line plus the two Added-after-Discussion entries.
- **G1.** The D10 `typescript-checkout` kind, in langtable and in gatecli's `redFirstKinds`.
- **G2.** One neutral helper covering the checkout, the worktree build when the directory is missing, the link, the per-tier run and the JUnit judgement. Both `python-checkout` and `typescript-checkout` call it.
- **G3.** `buildsFirst` reads `red_first_shared_build`, so python-checkout runs no build in the checkout.
- **G4.** python-checkout runs `gate.build` in the worktree when the root holds no `.venv`.
- **G5.** Classnames are joined to the tier's `dir`.
- **G6.** The four-step judgement and the two unjudged causes.
- **G7.** D1/D2 completed: the row's `red_first` is `typescript-checkout`, with its criterion.
- **G8.** D7: the plan overview block, `darn-template-write.md`, the darn recipe comment, `NewRedFirstGate`'s comment and `template.yaml` name the hub's row and the counter kinds, not a fixed list.
- **G9.** D17 docs: `typescript-hub.md`, `languages.md`, `python-hub.md`, `gate-farm.md`.
- **A1/A2.** The Added entries keep the four npm/vitest facts unpinned. They ask the record, not the code, to state each fact's fallback, so no diff change is required.

**Changes → goal point**
- **C1** `langtable.go` kind and names, `languages.yaml` `red_first: typescript-checkout`, `langtable_test.go` row → G1, G7.
- **C2** `redfirst.go`: registry entry, the two runner functions, help text and exit doc → G1, G2. Its `doc.go` paragraph is forced by C1–C5.
- **C3** `redfirstcheckout.go` (the new helper: checkout, `ensurePackages`/`buildInWorktree`, link, per-tier loop, `judgeCheckoutRun`) → G2, G4.
- **C4** `redfirstpython.go` moved onto the helper, plus the `redfirstpython_integration_test.go` build row → G2, G4.
- **C5** `redfirsttypescript.go` (selection, `filesUnderTierDir`, `judgeTypeScriptRedFirst`) and its integration test → G1, G5, G6.
- **C6** `junit.go` (`cases`, `failedSuites`, suite attributes) → G6.
- **C7** `gatecli/tiers.go` `planTierRuns` clears `SharedBuild` for a checkout unless the row sets `RedFirstSharedBuild`, plus the `tiers_test.go` rows → G3. It is not done inside `buildsFirst` itself. The summary states why: one place feeds `buildsFirst`, `buildPlan` and build-only runs. The effect matches G3, so this is no finding.
- **C8** `test_integration_test.go` switches the scoper to `dotnet` → forced by C7: the existing test needs a row that builds in a checkout. This is not a loosened check.
- **C9** `keynames.go` `buildKey` and `typescriptimpact.NodeModulesDirName` → forced by C3–C5.
- **C10** `gateslot.TiersValue` opens with a `- language:` line, plus `config_test.go` → G8 (the "rendered value" for the overview block). As a side effect the line also reaches the webster, weaver and plan-review prompts. That is forced by the chosen mechanism.
- **C11** `loom-block-plan-overview.md` → G8.
- **C12** `template.yaml` scoper comment → G8. The counter/results half of D7 was already met at the base: `template.yaml` lines 15 and 19–21 list every counter kind and its results rule.
- **C13** `darn-template-write.md`, `darn-recipe.yaml` comment, `loomshed/redfirstgate.go` comment → G8.
- **C14** `loomshed/doc.go`, `shedrecipe/doc.go`, `docs/overview.md` → forced: they carried the same stale "neither go nor dotnet" claim G8 removes.
- **C15** `docs/typescript-hub.md`, `languages.md` (the `red_first_shared_build` line, the counter concern, the typescript row's farm block, the kinds table row, the Adding-a-language steps), `python-hub.md` Red-first section, `gate-farm.md` node-dist, npm-lock, dependency directories, run preparation and install through the build → G9.

No change traces to nothing.

**Goal point → changes**
- G1: C1, C2, C5
- G2: C2, C3, C4
- G3: C7 (C8 forced)
- G4: C3, C4. The trigger differs from the record; see finding 1.
- G5: C5
- G6: C5, C6
- G7: C1
- G8: C10–C13
- G9: C15
- A1/A2: nothing required in the diff.

**Findings**

1. **MEDIUM, `decision`**
   - **Where:** `internal/gatecli/redfirstcheckout.go` `ensurePackages`/`holdsPackages`, and `docs/python-hub.md` Red-first section.
   - **What:** The worktree build runs only when neither the root nor any fitting tier's `dir` holds the package directory. G4 and D10 say it runs "when the worktree root holds no `.venv`/`node_modules`".
   - **Evidence:** `redfirstcheckout.go` (diff 005, lines 458–476) checks `holdsPackages(dirs, …)` over the root plus each tier `dir`. `decision-record.md` lines 94–95 and 111–112 say "When the worktree root holds none". The summary's Design decisions section records this as the writer's own choice, with no `Pattern-Departure:` trailer and no Added entry.
   - **Fix:** Leave the code in place. Defer to the run's parent to rule whether the root-or-tier-dir trigger is accepted. The summary argues the root-only rule would rebuild and then fail on a Python hub whose `.venv` sits in the tier's `dir`.

No other scope findings: every goal point has a change, and every change traces to a goal point or is forced by one.

Tool calls:
1. Grepped `internal/gateslot/template.yaml` for its results/counter comments and `docs/languages.md` for its kinds table, and read `git diff --stat`. The manifest held only the diff hunks of these files, not the unchanged lines that show D7's counter/results text and D17's kinds rows were already present.

No throwaway repositories created.
