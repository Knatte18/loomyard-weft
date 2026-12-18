```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I listed what each change in the diff forces elsewhere and checked whether those places still hold.

**Affected set per change**

- **`stencilstore` fragment nesting**
  - What changed: `writeEngineBlocksInPlace` became `writeIncludesInPlace` with `levels`; `readInclude` gained a `levels` parameter and now raises the missing-fragment refusal itself; the new refusal reads "past the 2 levels fragments nest".
  - Covered:
    - Callers: `ReadSet` and `ReadForEngine`, both updated.
    - Tests: `TestReadSet` and `TestReadForEngine` gain rows; `TestMultiLLMEntry_ConstructionFailures` is renamed to `IncludeNestedPastTheDepth` and asserts the new message.
    - Docs: `doc.go` gains a Fragments section, the file header is updated, and `pattern/PATTERN-stencil-ownership.md` gains a bullet.
    - Repo-wide grep finds no other use of `writeEngineBlocksInPlace` or `plainIncludes`.
  - Not covered:
    - `internal/seatengine/table.go` `validateStencil`, which runs `stencilstore.ReadSet` output through its own nested-include check (finding 1).
  - Not a finding:
    - `internal/stencil/stencil.go:33,118`: `FillWith` still refuses a block that carries an include. Its callers pass blocks `ReadSet` has already expanded, so that wording still holds for `FillWith`.
    - `docs/research/one-instruction-per-job.md:65`: the "How a text is shared today" table still says fragments go one level deep. That is a dated research section; its preamble outcome and index entry are updated, which is what `PATTERN-research-preamble` asks.
- **`ReadRubric` signature gains `engine`**
  - Covered: every caller is updated: `bouncer.go:1989` and `bouncer.go:2076`, `entries_burler.go:169` and `entries_burler.go:467`, `contracts/stencils/rubric_test.go:83`, and `rubric_test.go`.
  - Not a finding:
    - Rubric stencil headers (`loom-rubric-*.md`) talk only about markers, so they stay true.
    - `docs/benchmarks/test-redundancy.md:2368` is a measurement report.
- **`BurlerHalfDeps.Rubric` seam is now `func(ModelChoice)`**
  - Covered: the one production writer (`entries_burler.go:194`), the test spec (`burlerreview_test.go:69`) and the reader (`burlerreview.go:365`).
  - The other `Rubric:` hits are `Profile` string fields, not this seam.
- **`seatEngine` and `env.DefaultEngine` used for the rubric engine**
  - Covered: `loomcli/wiring.go:1227` sets `DefaultEngine`.
  - `battencli/wire.go` and `loomrecipe/firstsession.go` leave it unset. Neither builds a BurlerReview producer: batten has no burler rows, and `firstsession` only evaluates gates.
  - Not covered: the field's doc comment (finding 2).
- **Bouncer and arbiter now read through `ReadForEngine`; new `parentTextEngine` const**
  - Covered: the shipped `contracts/stencils/bouncer/*` stencils and the arbiter stencils contain no `{{template}}` action, so the output does not change.
  - `RenderSeedPrompt`, `RenderJudgePrompt`, `RenderVerifyPrompt` and `shedarbiter.Prompt` keep their signatures, so `shuttleparity/producers_test.go` is unaffected.
  - The doc comments are updated.
- **PATTERN, commit messages, stencil wording**
  - My directive declares no PATTERN changes, so there is nothing to check as landed.
  - The `PATTERN.md` index text for `PATTERN-stencil-ownership` still holds.
  - The `Loosened-Check:` trailer on 606df22 names the renamed test and the cause it observed. The refusal is still tested at the new depth.
  - The diff changes no stencil text.
  - The `bouncer.go` length (2272) equals its ratchet entry.

**Findings**

1. **LOW · consistency** — `internal/seatengine/table.go:505-521` (`validateStencil`)
   - Its doc says it "checks that no included block includes another", and its error says "includes resolve one level deep".
   - `stencilstore.ReadSet` now writes a fragment's own fragment in place, so this check never sees a nested fragment.
   - The only thing it still catches is an engine block that carries an include, so its wording contradicts the two-level rule this diff introduces.
   - Evidence: `table.go:505,519`; `engineblock.go:73`, `engineblock.go:119-123`, `engineblock.go:161`.
   - Fix: reword the doc and the error to name what the check still catches (an engine block, or a block left unexpanded, that carries an include), or drop the check if it is unreachable.
2. **LOW · consistency** — `internal/shedrecipe/recipe.go:161` (`Env.DefaultEngine` doc comment)
   - The comment says it "holds shuttle.engine, which a MultiLLM seat with no engine in its model spec runs on".
   - The BurlerReview entry now also reads it, to choose the engine a review rubric is rendered for.
   - Evidence: `entries_burler.go:154`, `entries_burler.go:169`.
   - Fix: state the field's meaning without listing who reads it, e.g. "the engine a model choice with no engine launches on".

**Tool calls**

1. grep for old-rule wording ("one level deep", `writeEngineBlocksInPlace`, `plainIncludes`) and for `Rubric` seam writers: the manifest held no search for stale nesting wording or seam implementers.
2. Read `internal/stencil/stencil.go` 22-40 and 95-130, and `internal/seatengine/table.go` 495-530: the first grep surfaced these nested-include checks, which the manifest lacked.
3. grep of `docs/`, `contracts/specs/`, `pattern/` and stencil headers for `ReadRubric`, `stencilstore.Read` and `ReadForEngine` mentions: the manifest held no doc or stencil-header readers of the changed behaviour.

I created no throwaway repository.
