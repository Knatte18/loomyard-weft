---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: _lym/landing/summary.md#Design decisions
    summary: The goal's first line asks to let every stencil include a fragment, but production readers outside the Bouncer, the arbiter and ReadRubric still read with plain stencilstore.Read and resolve no fragment.
    fix: "Choose one. (a) Accept the three-reader reading: the goal's second sentence and the study's limits list (docs/research/one-instruction-per-job.md:73-74) name only ReadRubric, the Bouncer and internal/shedarbiter, and the summary's bullet 'The other plain stencilstore.Read callers are unchanged' already states it; then leave the code as it is. (b) Hold the literal reading: move every remaining production stencilstore.Read caller that fills a prompt template to stencilstore.ReadForEngine with its seat's engine, such as internal/orchengine/prompt.go:305/352/361/391, internal/autonomyengine/forward.go:36-65, internal/autonomyengine/answerer.go:107/386, internal/autonomyengine/relay.go:211, internal/parentdirective/parentdirective.go:39/93/111 and internal/dobbyengine/describe.go:111, leaving existence probes such as internal/shedadapters/bouncer.go:378/382 as plain Read. Unverified: which engine each of those producers knows for its seat."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/seatengine/table.go:519
    summary: validateStencil's error still says includes resolve one level deep, which contradicts the two-level fragment rule this diff introduces in stencilstore and PATTERN-stencil-ownership.
    fix: "In internal/seatengine/table.go, keep the check (it still catches an include stencilstore left unexpanded, such as a non-bare {{template \"x\" .}} inside a fragment, since writeIncludesInPlace only replaces the bare action), but reword its error at line 519 to name that case, e.g. \"seatengine: seat %q: include %q carries an include stencilstore did not resolve; way forward: write it as the bare {{template \\\"<name>\\\"}} within the fragment nesting depth\", and reword the doc line at 505 from 'It also checks that no included block includes another' to 'It also checks that no included block carries an include left unresolved'. Unverified: whether a test asserts the old message text; grep internal/seatengine for 'resolve one level deep' before changing it and update any such assertion to the new text."
  - id: F3
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/shedrecipe/recipe.go:161
    summary: Env.DefaultEngine's doc comment names only MultiLLM seats as its reader, but the BurlerReview entry now also reads it to pick the engine a rubric is rendered for.
    fix: "Replace the comment at internal/shedrecipe/recipe.go:161 with one that states the field's meaning without listing readers, e.g. '// DefaultEngine holds shuttle.engine, the engine a model choice that names no engine launches on.'"
---

### [LOW] The literal "every stencil" goal is met only for the three named readers

**Location:** `_lym/landing/summary.md` (Design decisions), with the remaining readers repo-wide
**Issue:** The board entry opens "Let every stencil include a fragment."
The diff makes ReadRubric, every Bouncer stencil read and the arbiter's reads go through `stencilstore.ReadForEngine`, which is what the entry's second sentence names.
Some 35 other production readers, such as `internal/orchengine/prompt.go:305` and `internal/autonomyengine/forward.go:36`, still use plain `stencilstore.Read`, so their stencils still cannot include a fragment.
The summary states this choice openly, and the study's task list and limits list support the three-reader reading, so this is the parent's call rather than a defect to fix blind.

### [LOW] seatengine's nested-include refusal still speaks of one level

**Location:** `internal/seatengine/table.go:519`
**Issue:** `validateStencil` runs on `stencilstore.ReadSet` output, which now writes a fragment's own bare fragment in place.
Its error still reads "includes resolve one level deep", which now contradicts `stencilstore`'s two-level rule and the new PATTERN background bullet.
The check itself stays reachable for an include that is not the bare action, so it should be reworded rather than removed.

### [NIT] Env.DefaultEngine doc names only one reader

**Location:** `internal/shedrecipe/recipe.go:161`
**Issue:** The field's doc says it is the engine "a MultiLLM seat with no engine in its model spec runs on".
`burlerReviewEntry` now also reads it through `seatEngine` (`entries_burler.go:154`, `entries_burler.go:169`), so the comment is an enumerated-reader list that this diff made stale.

## Rejected

- code-correctness F1, the escalation texts' engine-block refusal names a misleading way forward: latent, since no shipped escalation, decision or notice stencil carries any template action. The constraint that such texts include no engine block is stated at `parentTextEngine` and in the PATTERN background, and the refusal still fails loudly.
- code-correctness side note, `contracts/stencils/rubric_test.go` checks the marker allowlist only on a rubric's raw text: no shipped rubric includes a fragment yet. The summary records that a rubric that later includes one needs that test to seed it.
- code-affected-set's suggestion to drop `validateStencil`'s check as unreachable: it is still reachable for a non-bare include inside a fragment, so F2 keeps the check and rewords it.

## Holistic notes

- Focus 1: `ReadForEngine` resolves bare fragments in every stencil it reads. `fragmentLevels` bounds the depth, so a cycle ends in the past-depth refusal, and a missing fragment ends in an error naming its direct includer. Not a defect.
- Focus 2: no direct `stencilstore.Read` remains in the Bouncer, Burler review or arbiter render paths, apart from the `NewBouncer` existence probe at `bouncer.go:378/382`. Seed, judge, verify and parent-review reads take the engine `Shuttle.EngineName` resolves for that pass's model. Escalation texts take the documented empty `parentTextEngine`. Not a defect.
- Focus 3: `seatEngine` mirrors `shuttleengine.EngineSet.EngineName`, using `env.DefaultEngine` (`shuttle.engine`). The BurlerReview row has no `Shuttle` seam, so it cannot call `EngineName` directly. The build-time read uses round 1's choice, and every `Call` re-reads for `Pick(round)`, the same choice the spawn uses at `burlerreview.go:257`.
- Focus 4: the new rows in `TestReadForEngine`, `TestReadSet` and `TestReadRubric` pin the two-level path and the depth refusal. The burler test pins the seam's model choice. The multi-LLM rename keeps the refusal at the new depth, and its `Loosened-Check:` trailer names the change the answer key asks for. Test economy holds.
- Focus 5: no PATTERN changes are declared, and the `pattern/` background bullets match the code. The research preamble and index outcome are updated together. Comments follow scribe.
- Focus 6: every commit traces to task 2. Nothing from tasks 3–5 lands, and the diff edits no stencil text.
- Merge danger: `two-way` holds. No record format, config meaning, data deletion or push changes. `stencils` covers what the diff can break.
