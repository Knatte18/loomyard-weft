```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, I list what calls, reads or describes it, and whether the diff keeps that consistent.

**Set per change, covered or not**

1. **New fragment `loom-fragment-no-record-later`** (embedded, registered, given a markers row):
   - `contracts/stencils/stencils.go` embed and `entries` row: covered.
   - `markers_test.go` row: covered.
   - `internal/burlerengine/template_test.go` `fixStepIncludes` lists the sibling fragments only for the burler fix step. That step does not include the new fragment, so nothing is needed there: covered.
   - The doc comment in `stencils.go:251-252` and the fragment's own header (`loom-fragment-no-record-later.md:2`) both say "Every brief of a session told to file board notes or issues includes it". Not accurate: see finding 2.
2. **`{{template "loom-fragment-no-record-later"}}` added to six stencils:**
   - darn writer and Plan-Write are seat stencils. `ReadSet` resolves a top-level plain include into the blocks map: covered.
   - The Discussion-Write chair is a seat too, and its include is top-level. Its header comment was updated: covered.
   - The sampler is read through `ReadForEngine` (`internal/samplerengine/spec.go:107`): covered.
   - Board-tidy and reflection: see change 3.
   - Stencil headers that list their includes: the Plan-Write header (`loom-template-plan.md:6-7`) names "the four plan-format blocks". That does not claim to be the full list, so it is not stale. The darn writer header names no fragments either: covered.
3. **`TidyPrompt` and `RenderReflectionPrompt` now read through `ReadForEngine`:**
   - Callers: `spawnTidy` (`tidy.go:247`) and `TestTidyPrompt`. Both pass an engine, the behaviour is unchanged, and the test checks that no `{{` is left: covered.
   - `internal/dobbyengine/describe.go:98` and `tidy.go:120` still use `Read`, but those stencils gained no include: covered.
   - `pattern/PATTERN-stencil-ownership.md:46` says a producer that fills a stencil with no include map reads it through `ReadForEngine`. The diff now matches that rule: covered.
   - The `buildReflectionSpec` doc comment at `internal/frictionengine/spec.go:31` still says `stencilstore.Read`. Not covered: finding 1.
   - The board-tidy and reflection stencil header comments were updated: covered.
4. **The `PATTERN-test-stand-ins` index line and background bullet:**
   - The `PATTERN.md` line and `pattern/PATTERN-test-stand-ins.md:77-81` say the same thing. The index entry keeps its form (backticked key — rule — background link): covered.
   - This round's directive declares no PATTERN changes, so the "Declared PATTERN changes landed" check raises nothing.
5. **`board-policy.md` Notes bullet:** the file is embedded through `internal/heddleengine/shipped.go:40`. No test asserts its text: covered.
6. **Commit messages:** both state what the diff does. No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer is needed or present: covered.

**Findings**

1. **LOW · consistency · `internal/frictionengine/spec.go:31`** — The `buildReflectionSpec` doc comment still says the prompt "is read from deps.StencilsDir with stencilstore.Read". The diff switched `RenderReflectionPrompt` to `stencilstore.ReadForEngine` (`spec.go:78`). Evidence: `internal/frictionengine/spec.go:31` and `:78`.
2. **LOW · consistency · `contracts/stencils/loom/loom-fragment-no-record-later.md:2` and `contracts/stencils/stencils.go:252`** — Both comments claim every brief that tells a session to file board notes or issues includes the fragment. The diff deliberately leaves some out:
   - The sessions that read the board policy instead, by the change description's own account (`_lym/landing/summary.md`, Design decisions).
   - `contracts/stencils/darn/darn-fragment-make-change.md:39,48` tells the writer to file `Decision for <slug>:` board notes. It is a separate stencil that does not include the fragment; it reaches the writer only beside `darn-template-write`, which does.

   So the comment states a set that does not hold, and nothing would catch it drifting.

**Tool calls**

- Grepped the dobbyengine and frictionengine read sites and docs, the include lists in the stencil headers, and the `ReadForEngine` mentions in pattern and stencilstore docs. My context did not yet hold the package docs or the stencil headers.
- Read `internal/frictionengine/spec.go:26-41`, the Plan-Write stencil header, and `pattern/PATTERN-stencil-ownership.md:40-50`. My context lacked the `buildReflectionSpec` doc comment and the rule text the grep pointed to.

I created no throwaway repositories.
