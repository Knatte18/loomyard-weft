---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    location: internal/kwinplace/doc.go:43
    origin: lens:code-correctness
    summary: "The rewritten homes paragraph is false for a window that already has a home and opens elsewhere under the off mode, and it no longer says that a window whose placement failed takes no home."
    fix: "In internal/kwinplace/doc.go replace the three comment lines 43-45, from `The window takes the desktop it lands on as its home.` through `for want of its parent orch's window.`, with these lines, each behind `// `: `A window with no home among the desktops takes the desktop it lands on as its home, also when its mode is off.` / `It takes none when it went untiled onto the last desktop, when its placement failed,` / `or when it was left where it opened for want of its parent orch's window.` / `A window with a home keeps it, also when it passed that home because it was full.` Change no code."
  - id: F2
    severity: MEDIUM
    class: design
    location: internal/yamlengine/layers.go:165
    origin: lens:code-correctness
    summary: "The new SetSparse sentence says an open-map entry's value is a string unless it starts with { or [, which is false for an open map with a shape, where a number is written as a number and a text value starting with [ stays a string."
    fix: "In the SetSparse docstring in internal/yamlengine/layers.go, limit the sentence at line 166 to an open map without a shape: `Where P has no shape, its value is a YAML flow mapping or list when its first non-blank character is { or [, and otherwise a string.` Then add the shaped forms right after line 179 (`An open map that shapes maps to a shape takes a key at any path the shape reaches, and at no other.`): `There a value is a string where the shape takes a string.` / `Elsewhere a value whose first non-blank character is { or [ is a flow mapping or list.` / `Any other value is a string where the shape takes a mapping, and else a scalar under the tag its own text resolves to.` These are the branches of setShapedValue in internal/yamlengine/set.go. Change no code."
  - id: F3
    severity: LOW
    class: design
    location: internal/weaverengine/run.go:825
    origin: lens:code-correctness
    summary: "The finishRun docstring says the first fixer of a re-entry runs on the last rung, but that holds only for the re-entry of a verify stop."
    fix: "In the finishRun docstring in internal/weaverengine/run.go line 825, change `and the first fixer of a re-entry runs on the last rung.` to `and the first fixer after a verify stop is re-entered runs on the last rung.` Change no code."
  - id: F4
    severity: LOW
    class: design
    location: internal/yamlengine/set.go:103
    origin: lens:code-correctness
    summary: "SetValues and SetResult.Unknown call a key known only when an open map takes it, but every key under a declared open map counts as known, and one its shape does not reach comes back as an error, never in Unknown."
    fix: "In internal/yamlengine/set.go change two comments. Line 103 (SetValues): `A key is known when it is a leaf or list key of the template, a declared open map or any key under one, or a key a per-name map takes.` Lines 32-33 (SetResult): `Unknown lists the requested keys that are not known: neither a leaf or list key of the template,` / `nor a declared open map or a key under one, nor a key a per-name map takes.` Leave line 104 and the shape paragraph as they are. Change no code."
  - id: F5
    severity: LOW
    class: consistency
    location: internal/yamlengine/doc.go:13
    origin: lens:code-affected-set
    summary: "The package doc still says every layer operation but DropTemplateEqualNames takes openMaps, and a wholeEntries flag where it reads units, though RemoveKeys takes neither and Prune reads units without the flag."
    fix: "In internal/yamlengine/doc.go replace lines 13-14 with these lines, each behind `// `: `Each takes openMaps, but for [RemoveKeys], which takes only the keys to remove,` / `and [DropTemplateEqualNames], which takes the per-name maps alone.` / `[Merge], [Strip], [LeafPaths] and [AnnotateLeaves] also take a wholeEntries flag:` Keep the blank comment line and the list that follow. Change no code."
---

The diff changes comment lines only, and every changed comment traces to a listed item or repeats a claim that a listed item corrects.
Five sentences are still wrong or incomplete.
No finding blocks.

### [MEDIUM] The homes paragraph is false for a window that already has a home

**Location:** `internal/kwinplace/doc.go:43`

**Issue:** The new text says the window takes the desktop it lands on as its home, with exceptions only for overflow and for a parent orch's window that was not found.
`updatePlaces` calls `rehome` only when `placed.Home == ""` (`places.go:280-285`).
Under the off mode, a window with home A that opens on B therefore keeps A, reached from `flow.go:300-304`.
The old wording, "or was left where it opened", also covered a window whose placement failed.
That window ends in `Settle`, which sets no home (`flow.go:180-184`, `places.go:129-145`), and the new wording leaves it out.

### [MEDIUM] The open-map value rule in SetSparse ignores shapes

**Location:** `internal/yamlengine/layers.go:165`

**Issue:** A key under an open map with a shape goes through `setShapedValue` (`layers.go:248-252`), not through `openMapEntryNode` alone.
There a text value is always a string, also when it starts with `[`, and a single value takes the tag its own text resolves to (`set.go:529-543`).
`SetValues` states these forms in its shape paragraph, but `SetSparse` states none, so its new sentence reads as the rule for every open map.
`internal/configengine/set.go:242` passes shapes to `SetSparse`, so the case occurs.

### [LOW] The last rung holds only for the re-entry of a verify stop

**Location:** `internal/weaverengine/run.go:825`

**Issue:** `reentryFixer` needs `st.Stop.Kind == stopKindVerify` (`run.go:856-859`).
After a batch or needs-parent stop is re-entered, the first fixer takes the rung `nextFixerRung` returns, which is the first rung when no fixer has run.

### [LOW] A key a shape does not reach is not listed in Unknown

**Location:** `internal/yamlengine/set.go:103`

**Issue:** `unknownKeys` accepts a declared open map and any key under it, whatever the shape (`layers.go:341-356`).
`shapedKeyError` then returns an error with an empty `SetResult` (`set.go:215-217`).
The new wording, "one an open map or a per-name map takes", puts such a key in `Unknown`.
It also leaves open whether the open map's own path is known, which it is.
The same wording stands at `SetResult.Unknown` (`set.go:32-33`).

### [LOW] The package doc keeps the claim the layers.go header dropped

**Location:** `internal/yamlengine/doc.go:13`

**Issue:** The corrected header of `layers.go` says which operations share the notion of a unit.
The package doc still says each operation "takes openMaps and, where it reads units, a wholeEntries flag", with `DropTemplateEqualNames` as the only exception.
`RemoveKeys` takes only `existing` and `keys` (`layers.go:463`), and `Prune` takes no `wholeEntries` (`layers.go:427`).

## Rejected

- `internal/weavercli/reset.go`, the help text saying `finished` means the call "only completed an earlier reset's commit" (lens code-affected-set):
  the text is a string literal and no listed comment, and the record's added entry keeps the diff to comments, so no change to this diff can fix it.
  The observation is right: `resetOverAbsentState` also returns `Finished` when only the marker was left to remove.

## Listed items the diff leaves unchanged

Each old comment holds against the code:

- `partsplice.go`: the header, and the carry-over blocks of `## Open risks`.
- `homeread.go`: the `parentOf` line describes a parameter of `planMovedWindows`, right below it.
- `render.go`: the header is about what the attempt reads, and the prompt already carries the journal.
- `record.go`, `outcomeFault`: `PostBatchChecks` writes the plan and restamps the fingerprint, and a failure there reaches the fault outcome.
- `record.go`, `endAttempt`: the comment already says "when one parsed".
- `reset.go`, `ReadPlanAt`: "name" is the parameter.
- `state.go`, `LoadState`: a save through `internal/state` keeps the keys the type does not declare.
- `follow.go`: a unit copied in from the template carries none of the template's comments.

I found no listed case where the comment is right and the code wrong.
One claim is not settled: whether a window that takes its title only after KWin adds it can show on another desktop before `arm.js` moves it, which bears on `internal/kwinplace/doc.go:52-53`.
I ran no test or build, since no code line differs.
