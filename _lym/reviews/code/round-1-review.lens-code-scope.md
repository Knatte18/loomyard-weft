```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the goal point that asks for it.

**Goal points** (the decision record holds no `Added after Discussion` entries):
- G1: Let every stencil include a fragment.
- G2: `ReadRubric` reads through `stencilstore.ReadForEngine`, given the engine of the seat it renders for.
- G3: The Bouncer reads through `ReadForEngine`, given the engine of the seat it renders for.
- G4: `internal/shedarbiter` reads through `ReadForEngine`, given the engine of the seat it renders for.
- G5: A fragment may include one more level.

**Changes and what each traces to:**
- **C1, two-level nesting.** Files: `internal/stencilstore/engineblock.go` (`fragmentLevels`, `writeIncludesInPlace`, `readInclude` levels, the depth refusal), `doc.go` (Fragments section), `engineblock_test.go` (new rows). Traces to G5.
- **C2, missing-fragment refusal moved into `readInclude`.** File: `engineblock.go:155-157`. Forced by C1: a fragment two levels down must name its own includer. This also gives `ReadSet` that refusal, which is a side effect of the same move, not new scope.
- **C3, `ReadRubric` takes an engine.** Files: `rubric.go`, `rubric_test.go` (include row, engine const), and the caller update in `contracts/stencils/rubric_test.go`. Traces to G2; the test edits are forced.
- **C4, Burler review rubric read per seat.** Files: `entries_burler.go` (`seatEngine`, the `burlerRoundProfile` engine parameter, the `Rubric` seam taking a `ModelChoice`), `burlerreview.go` (seam signature, `Pick(round)`), `burlerreview_test.go`. Traces to G2: the caller must supply the seat's engine.
- **C5, the Bouncer's reads.**
  - Seed, judge, verify and parent-review templates are read for their pass's engine: `bouncer.go`, `bouncerverify.go`.
  - Escalation, decision and notice texts are read for `parentTextEngine`: `bouncer.go`, `bouncerdecision.go`, `escalation.go`.
  - Traces to G3.
- **C6, the arbiter's reads.** Files: `shedarbiter/prompt.go` (`Prompt`, `editScope` engine). Traces to G4.
- **C7, multi-LLM refusal test renamed and deepened.** File: `shedrecipe/entries_multillm_test.go`. Forced by C1, since the old two-level chain is now legal. The commit carries a `Loosened-Check:` trailer.
- **C8, docs.**
  - `pattern/PATTERN-stencil-ownership.md` gains the rubric, parent-text and nesting bullets. Forced by C1, C3 and C5: the background otherwise says fragments are one level deep.
  - The `docs/research/one-instruction-per-job.md` preamble outcome and the `README.md` index entry are forced by `PATTERN-research-preamble`.
- **C9, commit f187eac (bouncer.go back under its ratchet).** This only trims C5's lines: the file is 2272 lines and the ratchet entry is 2272. Forced.
- No hunk traces to none.

**What builds each goal point:**
- G1: C1 to C6, but only for rubrics and the Bouncer's and arbiter's stencils. Every other production `stencilstore.Read` caller is left alone (see finding 1).
- G2: C3 and C4.
- G3: C5.
- G4: C6.
- G5: C1 and C2.

**Findings**

1. **Severity LOW, class `scope`.** Location: `internal/stencilstore` callers repo-wide, for example `internal/orchengine/prompt.go:305`, `internal/autonomyengine/forward.go:36` and `internal/parentdirective/parentdirective.go:93`.
   - Summary: G1 reads "Let every stencil include a fragment", but production prompt templates read through plain `stencilstore.Read` still resolve no fragment. Examples are `orchengine/prompt.go:305/352/361/391`, `autonomyengine/forward.go:36-65`, `answerer.go:107/386`, `relay.go:211`, `parentdirective.go:39/93/111` and `dobbyengine/describe.go:111`, among others.
   - Evidence: the board entry body says "Let every stencil include a fragment." The task heading at `docs/research/one-instruction-per-job.md:521` says the same, and lines 522-523 name only the three readers as the method. The repo-wide grep shows the remaining readers. `_lym/landing/summary.md` (the "other plain `stencilstore.Read` callers are unchanged" bullet) leaves them deliberately.
   - Why LOW: the goal's method sentence names only `ReadRubric`, the Bouncer and the arbiter, and the study's limits list (lines 73-74) names only those three. The literal "every stencil" is therefore not met, but the evident intent is.
   - Fix: either the parent confirms the three-reader reading, or the summary's design decision cites the goal's second sentence as the definition of "every stencil".

Tool calls: none. Everything was in the inherited context, and I created no throwaway repositories.
