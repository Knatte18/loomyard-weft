```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I map each change in the diff to the decision it builds, and each decision to the changes that build it.

**Decisions.** The answer key is the decision record alone: the goal points under `## Goal → ## Change`, plus the one `Added after Discussion` entry.
- **G1:** Weave's gate element accepts `guards`, and Weave in `arras-recipe.yaml` gets a guard pass on `darn-guards`.
- **G2:** Remove the `Parent-Align` row from `arras-recipe.yaml`, with every reference to it in code, tests, stencils and docs.
- **G3:** Remove the `parent-align` gate key from the hub `gate.yaml` and from the `//lym:only` markers in `cmd/lym`, unless something else uses it.
- **G4:** Keep landingshed's Finalize path working without the row, and drop code only Parent-Align used.
- **A1** (parent's ruling):
  - The guard pass runs once at Done, row-level, the same for weaver and webster.
  - A failure goes to a cold fixer via `Env.GateFixer` within bounded attempts.
  - What the fixer leaves goes to Finalize, with a notice to the orch.
  - The pass runs under the new setting `arras.gate_fixer`, default `opus[high]`.
  - No `darn-guards` key, or the fixer off, runs no pass.
  - The hub `_bolt` `gate.yaml` key `parent-align` stays.

**Changes → decision**
1. **The Implementer `guards` element and the producer wrapper:** `splitImplementerGuards`, `guardPassWhenDone`, `loomshed.WithGuardPassOnDone` and their tests (`entries_implementer.go`, `guardpass.go`, `entries_implementer_test.go`, `guardpass_test.go`, the `shedrecipe` `doc.go` line) → G1, A1.
2. **The `arras.gate_fixer` setting** (`loomengine/arras.go`, `arras.yaml`, `keys.go`, `arras_test.go`) → A1.
3. **The `gatefix-body-guards` stencil:** registration and marker test, plus the `loomcli` `gatefixer.go` body table and the `guardsGateEntry` note skip → A1. These are forced by the fixer body the ruling's cold fixer needs.
4. **`arras-recipe.yaml`:** the Weave `guards` element, `on_done: Drift-Verify`, the row removed and the header comments → G1, G2, A1. The `darn-recipe.yaml` and `sampler-recipe.yaml` comment edits are forced by G2.
5. **The `tapestry-rows-before-motif.yaml` testdata** → forced by G2 and A1, since the fixture mirrors the recipe. The tapestry recipe needs no edit: it runs arras's rows inline, per `contracts/recipes/tapestry-recipe.yaml:6`.
6. **landingshed:**
   - The ParentAlign producer, its tests and the integration test are removed.
   - The `parent-align` fixer mode goes, `AlignFrom` and the over-cap halt go, and the `HoldsWork` and `CodeReviewOff` deps go.
   - `HandsBack` and `EscalateHalt` now name Finalize alone.
   - `parent_align_fix_attempts` is retired, and the template line is removed.
   - `readMergeBefore` and `parentMergeTip` move to `parentmerge.go`, with `TestParentMergeTip`. The `requireHalt` and `eventResolver` test helpers move along.
   - The `premerge_test` and `fixer_test` edits are reworked tests.

   This builds G2 and G4. The moves and the new tip test are forced by keeping the shared code.
7. **shedrecipe:** the registry row, `parentAlignEntry`, the conformance and `simple_test` rows, and the `bouncerEntry` `ReviewInputs` seam → G2, G4.
8. **loomshed:** `NameParentAlign`, the interrupt-policy row and the `doc.go` text → G2.
9. **The review-input seam is removed:**
   - `shedadapters`: amendment, bouncer, settle record, rubric and their tests.
   - `Env.ReviewInputs`, the `envkit` entries and `shed-recipe-spec.md`.
   - The rubric stencil's `## Review input` and its `rubric_test` rows.
   - `loomcli`: `subjects.go` and `wiring.go`.

   This builds G4, since its only source was the Parent-Align fixer report (`subjects.go`'s removed `fixerReportInput`).
10. **loomcli:**
    - The `landingdeps` removals: `codeBudgetZero`, `HoldsWork`, `CodeReviewOff`.
    - `sharedbootstrap` and `start.go` `isLandingProducer`.
    - The help text in `cli.go` and the `doc.go` lines.
    - The test renames across `loomcli`.

    This builds G2 and G4. The test renames are forced.
11. **gateslot:** the template key and comment, `goReadGates`, and the tests.
    - The `cmd/lym` `//lym:only` markers → G3.
    - The `internal/gatecli` farm-test markers and the `internal/pattern/overview_test.go` marker → forced by G3, since a marker naming a key the hub does not hold refuses the gate.
    - The hub-language docs' `gate.yaml` snippets → G3 and G2.
    - The hub `_bolt` `gate.yaml` is untouched, as A1 rules.
12. **reportengine `legacyParentAlignRow`** and the `wakes.go` `VerifyRows` → forced by G2, since removing `NameParentAlign` would otherwise lose the phase for older histories.
13. **Docs, specs and rule files:**
    - `docs/overview.md`, including the Weave guard-pass line.
    - The hub docs, the orch role files and the SVG diagrams.
    - The PATTERN files `PATTERN-gate-slot`, `PATTERN-sole-parsers` and `PATTERN-test-speed`.
    - The landing, model, plan and status specs, `implementer-spec.md`, and the package `doc.go` comments in `battenshed`, `boardengine`, `failuretrace`, `gatecli`, `mergeresolve` and `verifytree`.

    This builds G2. The Weave line builds G1.
14. **The landing fixer stencil:** the parent-align mode paragraph is dropped, and a `merged_tip` line is added → G4. The `merged_tip` line is forced, since only the removed paragraph named the merged tip.
15. **`shuttleparity` `buildFixer` mode** → forced by G4.
16. **`fabriccore` way-forward text** in `originended` and `originjudge` → G2.
17. **Fixture renames from Parent-Align to Finalize or Drift-Verify:** `arbiterstop`, `battencli`, `battenshed`, `beamcli`, `boardengine`, `dobbyengine`, `driftengine`, `impactset`, `shedarbiter`, `webstercli`, `websterengine`, `loomshed` `verifygate_integration_test`, `envkit` `fixedGateLists`. All forced by G2.
18. **loomrecipe test rework:** `haltAtPRReview`, the sequence and resume tests, `shape_test`, `coverage_guard`, `progress`, `recipe` entry numbers, and the `gatequiescence` filter → forced by G2 and A1.
19. **Research study preamble and README entry set to acted on** → forced by `PATTERN-research-preamble`.
20. **`filelength_test` ratchet lowered** → forced by `PATTERN-file-length`, since the files shrank.

**Decision → changes**
- **G1:** changes 1, 4 and 13 (the Weave line).
- **G2:** changes 4–8, 10, 12, 13 and 16–18.
- **G3:** change 11. The hub key's removal is deferred by A1, and the diff respects that.
- **G4:** changes 6, 9, 10, 14 and 15.
- **A1:** changes 1–5.

**Findings:** none. Every change traces to a goal point or to the ruling, or is forced by a traced change. Every decision is built by at least one change. The range carries no `Pattern-Departure:` trailer, and none is needed. Whether the scope is complete, for example dead code the removal left behind, is a question for the affected-set and correctness lenses.

Tool calls: none. Throwaway repositories created: none.
