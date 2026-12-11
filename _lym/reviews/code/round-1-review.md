---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/batcher/dag.go:217
    summary: Issue #440's guarantee that a card never runs ahead of its dependencies holds only when one of the two cards names an unparsed glyph ref, and nothing shows the reported card 7 did.
    fix: "Defer to the run's parent, who chooses one of two options. (a) Accept the gap. The new edge covers dependencies that an unparsed code-symbol ref signals, and a dependency no ref expresses stays invisible, as `_lym/landing/summary.md` already states under its design decisions. (b) Build the goal's second branch: a plan check that rejects a card whose dependencies are not declared. The plan format has no declared-dependency field, so (b) means a format change and belongs on a board note for a new task. Unverified: card 7's refs in `temperature-radial-columns`. Neither its plan nor its halt note `loom-halt-2.md` could be found under /home/knatte, and issue #440 gives only the stop text. So nothing establishes that commit 82bdc1ed1's `Root-Cause:` accounts for the reported grouping."
  - id: F2
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/batcher/estimate_test.go:183
    summary: The new TestPeakContext subtest passes without the fix. Under an empty temp root the old open of the symbol path fails with ENOENT on the missing `src` directory, never with `file name too long`, and diskSizes.Lines reads ENOENT as an absent file.
    fix: "In the subtest `a code symbol the plan's language cannot parse is read as no file`, keep the temp root in a variable, `root := t.TempDir()`. Before calling PeakContext, create the symbol's parent directory: `if err := os.MkdirAll(filepath.Join(root, \"src\"), 0o755); err != nil { t.Fatal(err) }`. Pass `batcher.DiskSizes(root)`. The path walk then reaches the long `Core#Casing.Configure(...)` component, which fails with ENAMETOOLONG on the old code, so the comment on the symbol becomes true. `os` and `path/filepath` are already imported in that file. The expected peak is unchanged: target dirs come from targets alone, and `internal/s` stays absent. Unverified: that the subtest then fails on the review base, since that needs a run of the base tree. The ENOENT path was checked with stat on this machine."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/planparser/targetdirs.go#refUnit
    summary: RefFile now treats an unparsed glyph as naming no file, but the sibling readers built on refUnit still read it as a path. RefScope gives it a file scope, targetDir maps it to directory `src`, and seedByPath seeds it as a File.
    fix: "In `refUnit` (internal/planparser/targetdirs.go), return `\"\", false, false` when `UnparsedGlyph(plan, body)` holds, before the closing `return body, false, true` fallback. Then remove the now-redundant `UnparsedGlyph` check from `RefFile`. Move the sentence about unparsed glyphs from RefFile's doc comment to refUnit's, which then says that such a ref names no unit. Unverified: that every existing row of TestRefFile, TestDAGBatchifier_* and TestPeakContext still passes once targetDir drops the symbol's directory. Run the batcher and planparser packages through the gate."
  - id: F4
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/weaverengine/run.go:792
    summary: clipBytes' new forward tail loop reads text[len(text)] and panics when every byte from the tail start to the end is a UTF-8 continuation byte. The backward head loop can likewise run below index 0.
    fix: "In clipBytes, bound both loops: `for head > 0 && !utf8.RuneStart(text[head]) { head-- }` and `for tail < len(text) && !utf8.RuneStart(text[tail]) { tail++ }`."
---

### [MEDIUM] Issue #440 is closed only for dependencies an unparsed glyph signals

**Location:** `internal/batcher/dag.go:217`

**Issue:** The goal expects the batcher never to place a card in a batch ahead of the cards it depends on, either by inferring the dependency or by a plan check that rejects undeclared dependencies.
The diff draws an edge between a card naming an unparsed glyph-shaped ref and every other card, in both directions (`unparsed[i] || unparsed[j]`).
That keeps plan order around such a card, and the dag test rows show both directions.
A dependency that no ref expresses gets no edge, and no plan check rejects it.
The reported stop names "card 6's measured figures", which is a data dependency, and no ref need express it.
Issue #439 from the same task shows its plan held `<dir>#<Type>.<Member>(...)` refs that its language could not parse, so the commit's root cause is plausible for #440.
It is still unproven, since card 7's refs are not available.
Choosing between the gap and a plan-format change is the parent's call.

### [MEDIUM] The estimator test does not reproduce the `file name too long` failure

**Location:** `internal/batcher/estimate_test.go:183`

**Issue:** The subtest's comment says the symbol "fails any open of it as a path".
Under `batcher.DiskSizes(t.TempDir())`, the old code opened `<tmp>/src/Core#Casing.Configure(...)`.
`src` does not exist, so Linux stops the path walk there with ENOENT before it checks the long component's length.
A `stat` of that shape under an empty directory returns `No such file or directory`.
`diskSizes.Lines` (`estimate.go:41-45`) maps `fs.ErrNotExist` to an absent file, and the old code then adds no read-set entry either.
So the old code yields the same peak, and the subtest passes without the fix.
The behaviour it guards stopped a run, so it should fail when the fix is reverted.
`TestRefFile`'s new row does pin `RefFile` itself.

### [LOW] refUnit's other readers still treat an unparsed glyph as a path

**Location:** `internal/planparser/targetdirs.go#refUnit`

**Issue:** `refUnit` falls back to `return body, false, true` for any ref the plan's language cannot parse, and `hasFileExtension` accepts the `.Configure(double)` suffix.
Only `RefFile` now guards it.
Under `none`, `RefScope` gives `src/Core#Casing.Configure(double)` a file scope, and `targetDir` keys it on directory `src`, which feeds the dag footprint and the estimator's package entry.
`seedByPath` seeds it as a `File`.
Nothing halts on these, but the package now holds two contracts for one ref shape.

### [NIT] clipBytes can index past either end on invalid UTF-8

**Location:** `internal/weaverengine/run.go:792`

**Issue:** The rune-boundary loops have no bounds.
An error string whose bytes from the tail start to the end are all continuation bytes makes the tail loop read `text[len(text)]`.
The reach is only malformed bytes in an error string, such as a non-UTF-8 file name.

## Rejected

- code-correctness finding 1 (an unparsed ref adds an edge but no `apart` mark): the goal asks only for order across batches, which the edge gives. A dependant sharing its dependency's batch runs after it in plan order. The apart rule keys on `RefCovers` and is unchanged, and making every unparsed card stand apart would forbid it from sharing any batch, which the record does not ask for.
- code-correctness list item 10 (the TestPeakContext subtest fails without the change): disproved by the ENOENT check behind F2. The open never reaches the long component under an empty temp root.

## Focus notes

Every focus entry was driven:
- Issue #440: F1.
- The edge's two directions and its batching cost: both directions hold. A dependant can still join its dependency's batch when the budget allows, so the cost is that cards cannot be reordered around an unparsed card. A malformed glyph under a language with an alphabet is rejected by `checkGlyphMalformed` before batching.
- The RefFile callers: F3. `cSharpSeed` under a `none` plan reaches a whole scope before and after the change, with a different reason text.
- clipBytes: its bounds are correct apart from F4. The comments on `stuckReasonBytes` and `truncateCause` still hold. The #439 batch-begin stop at `run.go:220` passes through `stopReason`, `truncateCause` and `clipBytes`, and through no other truncation on its way out through `shedadapters/weaver.go`.
- The tests: the dag rows and the weaver row each fail on the old code. The estimate subtest does not (F2).
