---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    location: internal/planglyph/alphabetscan_enforcement_test.go#alphabetReferences
    summary: The alphabet scan misses a dot import of quarry's glyph package, and with two imports of the package under different names it matches only the last name, so the change description's claim that it works under any import name does not hold.
    fix: "In alphabetReferences, collect every local name the file gives the glyph import path into a set instead of keeping the last one. For an import named \".\", also match every *ast.Ident (not only a SelectorExpr's Sel) whose Name is a key of scannedAlphabets. Keep the SelectorExpr match for every other local name in the set. Add two rows to the Detector subtest: a dot import (`import . \"<glyphImportPath>\"` with `var _ = CSharp`, want [CSharp]) and two named imports of the same path (`import (a \"<path>\"; b \"<path>\")` with `var _ = a.CSharp` and `var _ = b.Python`, want [CSharp Python])."
    origin: lens:code-correctness
  - id: F2
    severity: LOW
    class: consistency
    location: internal/batcher/dag.go:47
    summary: The exported Batch doc comment still states the re-sign boundary in C# terms at lines 47 and 56, though the diff made the rule kind-neutral and reworded the same rule in boundary.go and doc.go.
    fix: "In internal/batcher/dag.go, change line 47 from \"or it names a C# member the earlier card re-signs.\" to \"or it names a member the earlier card re-signs.\" and line 56 from \"whose C# re-sign it names\" to \"whose re-sign it names\"."
    origin: lens:code-affected-set
  - id: F3
    severity: LOW
    class: consistency
    location: _lym/landing/summary.md:46
    summary: The blast radius names planparser alone, but the diff also changes batch boundaries in internal/batcher, the re-sign checks in internal/planglyph, failure-trace matching through TargetHolds in internal/failuretrace, and ships a lens layer in internal/lenses.
    fix: "In _lym/landing/summary.md, change the line `**Blast radius:** planparser` to `**Blast radius:** loom`, one word covering plan validation, batching, the re-sign checks and the failure trace."
    origin: handler
---

### [LOW] The alphabet scan misses dot imports and a second import name

**Location:** `internal/planglyph/alphabetscan_enforcement_test.go#alphabetReferences`

**Issue:** `alphabetReferences` keeps one local name for the glyph import, the last one it sees (lines 281-289), and matches only `SelectorExpr` nodes whose `X` is that name (line 299).
A dot import sets the local name to `.`, and the unqualified `CSharp` it allows is an `*ast.Ident`, not a selector, so it is never flagged.
A file that imports the path twice under two names is checked only under the second.
D5's acceptance criterion holds, since the `TheCSharpConstant` row fails on a C# reference.
The change description claims the scan catches a reference "under any import name", and the focus asks whether it does "by whatever import form"; these two forms escape it.

### [LOW] Batch's doc comment still names the re-sign boundary as C#

**Location:** `internal/batcher/dag.go:47`

**Issue:** Lines 47 and 56 of the exported `Batch` doc comment say "names a C# member the earlier card re-signs" and "whose C# re-sign it names".
The diff made `resignTargets` read the plan kind's `ResignsMembers` alone and reworded the same rule in `boundary.go` and `doc.go` to "a member", leaving this comment as the one site that still ties the rule to C#.

### [LOW] The change description's blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md:46`

**Issue:** The `## Merge danger` section gives `planparser` as the blast radius.
The diff also changes which cards share a batch (`internal/batcher/boundary.go` `resignTargets`), how the re-sign checks parse a minted id (`internal/planglyph/resign.go`), which members `TargetHolds` matches for `internal/failuretrace`, and adds a lens layer under `internal/lenses`.
A wrong change in any of these breaks plan execution beyond the parser.
The `two-way` door holds: the diff changes no record or board format, no config meaning, deletes no data and pushes nothing.

## Rejected

- code-correctness finding 1 (LOW, `internal/planglyph/resign.go:94-98`): a row whose alphabet is `csharp` but whose kind is not csharp would make `ParseMintedID` error. D5 asks that `resign.go` reach the parse through the csharp plan kind, so the coupling is the record's design; only an edit to the shipped table reaches it, and no hub overrides a row.
- code-correctness finding 3 (NIT, `internal/planparser/targetdirs.go:299-302`): the fallback repeats `ParseRef`'s parse under the csharp kind. D5 asks for exactly this fallback behind the kind, so the finding is against the answer key.
- The `glyph-malformed` hint naming `language: go` for a slashed member glyph under a csharp or python plan: D5 asks for every other row whose alphabet parses the entry, the Go row included, and the hint's statement is true.
