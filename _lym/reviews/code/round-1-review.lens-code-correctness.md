```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each function or branch the diff adds or changes against a concrete input.

**Functions and branches, the case run, and the verdict**

1. **`weaverengine.clipBytes`** (`internal/weaverengine/run.go:784-797`)
   - Text of 600 bytes or less: returned whole. Correct.
   - The test's input, `"reed is gone "`×100 + `"socket closed"` (1313 bytes, ASCII): head is 300 and tail is `1313-300=1013`, so the result is 300 bytes + `...` + the last 300 bytes, which end in `"reed is gone socket closed"`. Correct.
   - A multibyte rune straddling byte 300: head steps back to the rune start and tail steps forward to the next rune start. The result is at most `head + 3 + (600-head)` = 603 bytes, the same bound as before. Head and tail cannot overlap, because `len > 600` gives `tail >= len-300 > 300 >= head`. Correct.
   - Invalid UTF-8 whose last 300 bytes are all continuation bytes: the tail loop indexes `text[len(text)]` and panics. The new forward loop introduces this; the head loop's walk below index 0 was already a risk. It is only reachable on malformed error bytes. NIT.
2. **`weaverengine.truncateCause` → `clipBytes`** for the #439 stop
   - `run.go:220` passes `err.Error()` through `stopReason` (`run.go:766`) to `truncateCause`. The cause holds no `; way forward: `, so the whole cause is the lead, and its last 300 bytes keep `: file name too long`. This is the only truncation on that path; `shedadapters/weaver.go:115-130` passes the reason on unclipped. Correct.
   - A way forward over 600 bytes: its head still starts with the marker and its tail is kept. Correct.
3. **`planparser.UnparsedGlyph`** (`glyphref.go:43-49`)
   - Empty ref: `classifyRef("")` gives a path, so false. Correct.
   - A `plan:` handle gives false; the doc says so. Correct.
   - `src/Core#Casing.Configure(double)` under none: glyph, `ParseRef` errors, so true. Correct.
   - `internal/a/a.go#Run` under go: parses, so false. Correct.
   - `internal/a/a.go#` under csharp: the Go self-glyph fallback parses it, so false. Correct.
   - A malformed glyph under go gives true, but the plan check (`validate.go:536`) rejects such a plan first. Correct.
   - Nil plan: `ParseRef` dereferences nil and panics. That is unchanged behaviour shared with `ParseRef` and `refsOverlap`, and `RefFile` guards nil before calling. Not a finding.
4. **`planparser.RefFile`** (`targetdirs.go:161-173`)
   - A symbol under none: previously `refUnit` returned the body, `hasFileExtension("Core#Casing.Configure(...)")` was true, and the estimator opened it. Now it returns `"", false`. Correct.
   - A path under none, `src/Core/Casing.cs`: the gate skips it and it maps to itself. Correct.
   - A file glyph under go maps to its file, as before. Correct.
5. **Downstream RefFile callers**
   - `cSharpSeed` with a none plan on a dotnet hub: the old bogus `File` gave whole scope via "neither inert nor a .cs file". The new empty seed gives whole scope via "names neither a file nor a type" (`dotnetimpact/derive.go:98`). The outcome is equal. Correct.
   - `pythonSeed`, `setGoModDir` and `coversDocGo` never matched such a ref to a real file. No change. Correct.
6. **`batcher.namesUnparsedGlyph`** (`dag.go:256-260`)
   - A card with `Uses: ["  src/Core#X  "]` under none: trimmed, so true.
   - A card whose refs are only paths: false.
   - A go plan with valid glyphs: false, so graphs are unchanged. Correct.
7. **`buildCardGraph`'s new `unparsed[i] || unparsed[j]` edge** (`dag.go:217`)
   - dag_test row 1 (card 3 uses an unparsed symbol): card 3 depends on cards 1 and 2. `openingCard` and `bestCandidate` gate on `dependenciesPlaced`, giving `{1},{2},{3}`. The old code gave no edge between 2 and 3 (`refsOverlap` fails both parses), so card 3 would join batch 1.
   - Row 2 (card 2 uses the symbol, card 3 a path): card 3 depends on card 2 through `unparsed[i]`.
   - Both directions hold, and every edge still runs from a lower index to a higher one, so the graph stays acyclic. A dependant may share its dependency's batch, after it in plan order (`sort.Ints`). Correct.
8. **`UnmetDependency`** over the new graph
   - A kept batch holding an unparsed card, with an earlier-numbered card still pending: `found` is true.
   - Every pending card numbered later: `found` is false. Correct.
9. **`buildCardGraph` apart set for unparsed refs** — gap, see finding 1.
10. **`TestPeakContext` new row**
    - The old code took `RefFile` to a file with a 420+ byte base name. `diskSizes.Lines` (`estimate.go:41-43`) treats only `ErrNotExist` as absent, so `ENAMETOOLONG` fails `PeakContext`.
    - With the fix, the row asserts startup + 3 + 5 + package 7 + tests 7. It would fail without the change. Correct.
11. **dag_test rows**: each would give `[[1,3],[2]]` on the old code and `[[1],[2],[3]]` on the new. Correct.

**Findings**

1. LOW — design — `internal/batcher/dag.go:217-222`
   - Summary: an unparsed glyph ref adds a dependency edge but never an `apart` mark.
   - Effect: a later Delete or Rename card that covers it can still share its batch, because `RefCovers` treats `src/Core#Casing.Configure(double)` as a file path that never equals the covered file.
   - Conflict with the docs: the `Batch` doc says "a card never shares a batch with one it covers" (`dag.go:57`). The new reason "whose overlap no comparison can rule out" (`dag.go:48`) argues for apart as much as for order.
   - Evidence: `internal/batcher/boundary.go:42-49` (`conflictsWithEarlier` only through `coversAny`) and `internal/planparser/targetdirs.go:181-196,229-231` (`RefScope` gives the unparsed ref `isFile`, and the equality compare fails).
   - Consequence: a same-batch done-check stop, not wrong code.
2. NIT — design — `internal/weaverengine/run.go:792-795`
   - Summary: the new forward tail loop indexes `text[len(text)]` and panics when the last 300 bytes are all UTF-8 continuation bytes.
   - Reach: only on invalid UTF-8 in an error string. A bound such as `tail < len(text)` closes it.
   - Evidence: `run.go:792-795`.

Tool calls:
1. `grep` of `conflictsWithEarlier`, `cardTargets` and `resignTargets` in `internal/batcher/boundary.go`, plus `DiskSizes.Lines`. The manifest had neither the cover and apart logic nor how the size source treats an open error.

No throwaway repositories created.
