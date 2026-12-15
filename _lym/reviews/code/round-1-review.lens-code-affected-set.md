```yaml
lens: code-affected-set
outcome: reported
```

I reviewed through the code-affected-set lens: what each change forces outside the lines it touches.

**Per change, the affected set and whether the diff covers it**

1. **The Parent-Align row and its producer are removed.**
   - Covered: recipe yaml, testdata yaml, loomshed name and interrupt policy, the shedrecipe registry and simple entries, loomrecipe tests, landingshed `HandsBack` and `EscalateHalt`, docs, orch role files, specs, SVGs and the PATTERN gate-slot, sole-parsers and test-speed entries.
   - Not covered: `CodePerchGate` (now called only from tests), `HaltFixerOverCaps` (now unused), and `docs/overview.md:1838` (an over-cap halt cause that no longer exists).
2. **The `parent-align` fixer mode and `AlignedTip` are removed from the stencil body.**
   - Covered: `FixerTable`, `fixer_test`, `shuttleparity`.
   - Not covered: the `FixerInputs.AlignedTip` comment at `fixer.go:55`, the stencil header line 9, and `landing-fixer-report-spec.md` lines 16–32 (its parent-change and escalate sections).
3. **The review-input seam and the `review_input` marker are removed.**
   - Covered: shedadapters, shedrecipe, loomcli, envkit, the rubric allowlist test, and `shed-recipe-spec`.
   - Not covered: an orphaned sentence left at `loom-rubric-code-review.md:193`.
4. **The `parent-align` gate key is removed.**
   - Covered: the gateslot template and `goReadGates`, every `//lym:only` marker, the hub docs, the test fixtures, and the PATTERN-test-speed table row at line 57.
   - Hub `_bolt` `gate.yaml`: left alone, as the ruling says.
5. **The `parent_align_fix_attempts` key is retired.**
   - Covered: `config.go` RetiredKeys, the template, `config_test`, and `docs/overview.md`.
6. **Weave gets a guards element and guard pass.**
   - Covered: `arras-recipe.yaml`, the tapestry testdata, shedrecipe `doc.go`, `gatequiescence_test`, the gateslot template comment, PATTERN-test-speed line 176, and `docs/overview.md:1777`.
   - Not covered: `shed-recipe-spec.md:166-168`, the PATTERN-test-speed table row at line 64, and `implementer-spec.md`.
7. **The new `arras.gate_fixer` setting.**
   - Covered: `arras.go`, `arras.yaml`, `keys.go` `FullKeyName`, `arras_test`.
   - Not covered: the arras key list in `docs/overview.md:1955-1961`.
8. **The new `gatefix-body-guards` stencil.**
   - Covered: `stencils.go` embed and registry, `markers_test`, and loomcli's `gateFixerBodies`.
9. **Parent-Align tests that also exercised the shared landing failure recorder are removed.**
   - Not covered: the trace and build-record assertions now have no test (finding 3).
10. **`reportengine` keeps the legacy row name.**
    - Covered: `timingspans`, `wakes`, and their tests.

**Findings**

1. **BLOCKING · design** — `internal/loomrecipe/recipekeys.go:104`
   - `CodePerchGate` lost its only production caller, the deleted `codeBudgetZero` in `landingdeps.go`. It is now called only from `samplerrecipe_test.go:96-107`.
   - This breaks `PATTERN-test-only-code`: every function in a production file must be reachable from a `main` package.
   - The `loomrecipe` package doc at `doc.go:38` still documents it.
   - Evidence: a grep for `CodePerchGate` finds only `recipekeys.go`, `doc.go` and `samplerrecipe_test.go`.
2. **MEDIUM · consistency** — `contracts/specs/shed-recipe-spec.md:166-168`
   - The spec still says only `DarnWrite`, `PlanWrite` and `DiscussionWrite` take a gate element's `fixer` key, and every other row refuses it.
   - The Implementer row now takes `fixer` and `guards` on its `guards` element (`entries_implementer.go` `guardsElementKeys`), and `shedrecipe/doc.go` was updated to match. The spec was not.
3. **MEDIUM · design (loosened check)** — `internal/landingshed/parentalign_test.go`, deleted
   - `TestMergeIn_PlanVerifyFailureRecord` was the only test of the shared `failureRecorder`, which Finalize still runs (`verifygate.go:125`, `:166`). It covered:
     - a told trace copied onto the landing failure record;
     - a trace error;
     - an empty HEAD skipping the trace;
     - a build-failure line writing a `build: true` record with the blocked tier.
   - No landingshed test now names `traceFailure` (grep empty), and no test checks `failure.Build`.
   - No commit carries a `Loosened-Check:` trailer.
   - Fix: move the trace and build-record rows into a Finalize gate test, such as `finalize_verify_test.go`.
4. **LOW · consistency** — `pattern/PATTERN-test-speed.md:64`
   - The gate-key table row for `darn-guards` still says "Darn-Write's guard pass, each time its verify gate passes".
   - The diff updated line 176 to name Weave's pass but left this row, which now names only one of the key's two sites.
5. **LOW · consistency** — `docs/overview.md:1838`
   - "Its causes are a spent or over-cap fixer and fix reviews out of rounds." The over-cap landing halt was Parent-Align's alone, via `judgeFixerChange`.
   - The diff fixed the same cause in `role-landing-halts.md` ("spent its cap or failed") but not here.
6. **LOW · consistency** — `internal/landingshed/handback.go:46-47`
   - `HaltFixerOverCaps` ("a fixer change over the caps that no fix review judges") has no writer left. Its only writer was the deleted `ParentAlign.judgeFixerChange`.
   - The goal says to drop code only Parent-Align used.
7. **LOW · consistency** — `internal/landingshed/fixer.go:55` and `contracts/stencils/landing/landing-template-fixer.md:9`
   - The stencil body no longer uses `{{.aligned_tip}}`. Yet the stencil header still lists `aligned_tip` as an optional value, and the `FixerInputs.AlignedTip` comment still calls it "the tip the parent's changes are read from".
   - The value is filled (`fixerrun.go:183`) but rendered nowhere, so it is a Parent-Align leftover.
8. **LOW · consistency** — `contracts/specs/landing-fixer-report-spec.md:16-32`
   - The spec still defines `## Parent changes` (with "empty in `finalize` mode") and an `escalate` verdict for "a parent change conflicts with a decision of the record".
   - `finalize` is now the only mode, and the stencil tells the fixer to "Judge no parent change and align nothing". The spec still describes the removed parent-align mode.
9. **LOW · consistency** — `contracts/stencils/loom/loom-rubric-code-review.md:193`
   - "A finding about an input file itself is never raised; each finding is about the code." This line was the tail of the removed `## Review input` section and now sits orphaned under `## Amendment`, where no input file exists.
10. **NIT · consistency** — `docs/overview.md:1955-1961`
    - The list of arras keys (`arras.plan.model`, `arras.implementer`, …) does not name the new `arras.gate_fixer`, which `arras.yaml` documents.
11. **NIT · consistency** — `contracts/specs/implementer-spec.md`
    - The recipe says the spec pins Weave's row and edges, but the spec says nothing about the row's `guards` element or the guard pass that now follows Done (grep for "guard" finds nothing there).

**Tool calls**
- Grep of the tree for review-input, `plan.gate_fixer`, fixer-row lists in specs, the fixer report spec's mode and escalate text, and the rubric orphan line: needed to find stale readers of the removed seam and of the fixer-key rule, which my context did not hold.
- Read of `shed-recipe-spec.md` lines 160–180, plus greps of `implementer-spec`, `llm-model-spec`, the `overview.md` arras-key list and `darn-guards` docs: needed to confirm the spec text and doc lists the guards element and the new key should update.

I created no throwaway repositories.
