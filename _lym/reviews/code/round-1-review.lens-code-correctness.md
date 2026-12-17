```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function, branch and rendering path the diff changes, one concrete input each.

**Per function or branch: the case run, and the result**

1. **`stencils.go` embed `LoomFragmentTestEconomy` and its `entries` row.** Case: `stencilstore.Read(dir, "loom-fragment-test-economy")` on a hub synced from this registry. The registry name matches the embed and the include name used at all five include sites. Correct.
2. **`burler-step-fix` through `composeFixPrompt` (`ReadSet` then `FillWith`).** Case: `IncludeNames` now returns three plain includes. `readInclude` reads the fragment, which has no engine block and no marker, so `FillWith` with the fix values and optional `[friction, self_check]` fills it. The pointer "`## Test economy` below" (line 58) resolves to the heading the include puts after line 145. Failure case: on a hub whose deployed stencils lack the fragment, `ReadSet` returns `Read`'s not-exist error, the same path the two existing fragments already take. Correct, nothing new.
3. **`darn-template-write` through `ReadForEngine` (plain includes written in place, leading comment dropped).** Case: a `bug` entry, so `bug_entry` renders the passage at line 112. The fragment lands at line 114, so "`## Test economy` below" in the bug passage resolves. Case: no bug label, so `bug_entry` is empty (it is in Optional) and the fragment still renders. Missing-fragment failure: refused with the existing way forward, "run lym stencil diff, then lym stencil sync". Correct.
4. **The three plan writer seats (`loom-template-plan`, `-part-writer`, `-parts-chair`) through `validateStencil` then `composeSeatPrompt`.** Case: the blocks map is now `{plan-format, plan-overview, plan-cards, test-economy, ...}`. The nested-include check runs `IncludeNames` on the fragment and finds no action, since its header names no template. The plan-cards block's new header text names the fragment but not as a `{{template}}` action, so it is not refused as nested. The fragment adds no markers, so the unfilled-marker check is unchanged. The bare "`## Test economy`" pointer in the block resolves in all three, because each includes the fragment, and no other stencil includes the block. Correct.
5. **`ReadRubric` on `loom-rubric-code-review`.** The rubric gains `{{.stencils_dir}}`, which it did not have at the base. Its only readers are `ReadRubric` (`bouncer.go:2098` and `:2185`, `entries_burler.go:160` and `:456`), and that fills `stencils_dir` as a required value. Empty `stencilsDir` case: an error naming `stencils_dir`, which `rubric_test.go:193-206` already pins. Correct.
6. **`ReadRubric` on the plan and discussion rubrics.** Both already carried `{{.stencils_dir}}`, so the filled path is unchanged. Correct.
7. **The twill raw reader of the plan and discussion rubrics.** `twill.go:93`/`:140` pass `stencilstore.Path(...)` as `rubric_path`, and the writer is told to "Read the rubric at `{{.rubric_path}}`" (`twill-directive.md:19`), so it reads the file raw, with no fill. Case: the Discussion-Write lens review. The rule text that used to be inline is now the literal `` `{{.stencils_dir}}/loom/loom-fragment-test-economy.md` ``. The discussion writer's stencil does not include the fragment (no match in `loom-template-discussion.md`), so neither the writer nor its forks hold the rule. **Wrong result: see finding 1.** The plan lens review sees the same raw reference, but the plan writer's own prompt includes the fragment and its forks inherit it, so the rule still reaches them there.
8. **`fixStepIncludes` in the test** (`internal/burlerengine/template_test.go:73`). It supplies the new include, so `FillWith` does not fail with an undefined template. Correct.
9. **`TestStencils_TopLevelMarkers` gets a marker-free row for the fragment.** The fragment declares no markers. Correct.

**Findings**

1. **MEDIUM, design.** Location: `contracts/stencils/loom/loom-rubric-discussion-review.md:27-28` and `:65-66`.
   - Summary: the Discussion-Write twill reader gets the test-economy rule as an unfilled marker path. The rubric's two test bullets now defer entirely to `` `{{.stencils_dir}}/loom/loom-fragment-test-economy.md` ``. That rubric is also read raw by the twill writer, so the writer and its lens forks see a literal `{{.stencils_dir}}` they cannot resolve. The discussion writer's stencil does not include the fragment either, so its lens review loses the rule's content: when a missing single-case test is a finding, the never-BLOCKING limit, and what a per-case test finding asks for. The change description's claim that "a path reference reaches every reader where an include would not" does not hold for this raw reader.
   - Evidence: `internal/loomengine/twill.go:140` (`RubricPath: stencilstore.Path(stencilsDir, "loom-rubric-discussion-review")`); `contracts/stencils/twill/twill-directive.md:19` ("Read the rubric at `{{.rubric_path}}`"); no match for `loom-fragment-test-economy` in `contracts/stencils/loom/loom-template-discussion.md`.
   - Fix: give the twill-read rubrics' raw readers a resolvable reference. Either put the deployed absolute path in through the twill directive, or include the fragment in the discussion writer's stencil the way the plan writers do.

**Tool calls**
- Base `loom-rubric-code-review.md` markers and the Go readers of the three rubrics: to learn whether `{{.stencils_dir}}` is new in the code rubric and who reads these rubrics. My context held only the base markers of the discussion rubric.
- `ReadRubric` callers and the `stencils_dir` tests: to confirm that every code-rubric reader fills the new marker and that an empty value is already pinned.
- `stencils_dir`, marker and rubric-path handling in `internal/twilldirective`: to learn how the twill writer gets the rubric.
- `contracts/stencils/twill/twill-directive.md` marker lines: to confirm the writer reads the rubric file raw.
- Includers of `loom-block-plan-cards` and of the fragment, plus the discussion and darn stencils: to confirm every block includer also includes the fragment, and whether the discussion writer does.

I created no throwaway repository.
