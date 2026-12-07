```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. For each function and branch the diff adds or changes, I ran one concrete input through the code by hand.

**Functions and branches, with the case run**

1. `codeOf` (alphabet.go:76): `"go"`, `"csharp"` and `"python"` return their entries. An empty or unknown `Lang` panics. Every caller passes a `Lang` set by `ParseRef` or by quarry's minted `Symbol.Glyph`. Before this diff the Go rename path already sent `sym.Glyph.Lang` to `quarry.Name`, so `Lang` is always set. Correct.
2. `createHandleGlyph`, success path, Python `plan:shapes.circle#Circle.draft`: returns a glyph with Owner `[Circle]` and Unit `shapes.circle`. The declaration then has Owner `"Circle"`, and quarry shells one class around the head, giving `#Circle.perimeter`. Correct.
3. `createHandleGlyph`, a body Go rejects (Go plan, `plan:` with an empty body): a `ParseError` in the Go alphabet, `namesRejectedBodies` is set, and the unit comes from `HandleUnit`. The result is `named` true with no owner, the same as before. Correct.
4. `createHandleGlyph`, C# rejected body: a handle-name-failed finding carrying the same way-forward text as before. The detail now reads `not a csharp glyph` where it read `not a C# glyph`. See F2.
5. `createHandleGlyph`, Python rejected body `Circle.draw(int)`: Python's `ParseError`, no rejected-body naming, and a finding worded for Python. Correct.
6. `createHandleGlyph`, an error that is not a `ParseError`: this happens only under a plan with no alphabet. Both callers are guarded: `CanonicalizeHandles` by `GlyphLanguage` (handle.go:296), and `createHandleResults` because `resolvePass` checks `GlyphLanguage` first (planglyph.go:306). The panic cannot be reached from a plan. Correct.
7. `createHandleGlyph` under Python, body `src/shapes/hexagon.py#` (a path only Go accepts): `ParseRef` returns a Go self glyph (glyphref.go:30-31), so the head is named as Go. This is unchanged from before. See F3.
8. `CanonicalizeHandles` declaration loop: the unit now comes from `g.Unit` and no longer from `HandleUnit` for Go and Python bodies that parse. For the Go and Python glyphs checked, the two give the same unit text, and the echo check compares against the same field. Correct.
9. `CanonicalizeHandles` name-failure way: C# with `NameReasonInvalidContainer` adds the qualifier hint as before. Go and Python add nothing. Correct.
10. `renameDeclSource` dispatch: a Go symbol goes to `goRenameDeclaration`, whose body matches the old non-C# path (var, const, interface-method receiver, rename). Correct.
11. `pythonRenameDeclaration`, symbol `def scale(self, by):` with owner `[Circle]` and new handle `resize`: the head becomes `def resize(self, by):` with Owner `"Circle"`. A new handle with no member name gives rename-old-unresolved. quarry's Python signature starts at `async`, `def` or `class` with no decorators (python.go:233-245), so the first whole-word match is the declared name. Correct for resolved symbols. One edge case is in F4.
12. `csharpRenameDeclaration`: same result as before, with `Lang` from `sym` (always C#). Correct.
13. `renameIdentifier` and `renameSignatureUnrenamed`: findings identical to the old inline ones. Correct.
14. `nameResigns` with a Python target `shapes.circle#Circle.scale` and head `def scale(self, by, about):`: Owner `"Circle"` is passed, quarry mints `#Circle.scale`, and `resignNamesTarget` accepts it. The head `def resize(...)` is refused with the Python way forward. Go and C# behave as before. Correct.
15. `mintedResignIDs`, `resignCollisionFindings` and `RebindResigns` with the C# test removed: a Go or Python arrow is accepted only when its id equals the target's, so these filters behave as before. `RebindResigns` still runs only under `ResignsMembers`. Correct.
16. `isInterfaceMethod` (plangate.go:127): a Go method signature `Area() int` is true, as before. A Python method is now false. C# is false, as before. Correct.
17. `planKinds[PlanNone]` seeding, with a none plan on a dotnet or Python hub:
    - A `.cs` or `.py` path becomes a File seed.
    - A directory or glyph-shaped ref becomes a seed with neither File nor Types/Module, which sends the scoper whole (dotnetimpact derive.go:98-99, pythonimpact derive.go:95).
    - A non-`.cs` file on a dotnet hub goes whole, and a missing `.cs` file goes whole.
    - Inert-only seeds give the empty scope, the same as under the csharp and python kinds.

    No unsafe narrowing. Correct.
18. `TestAlphabetCodes_CoverEveryTableAlphabet`: it checks only that each alphabet has a map key. See F1.

**Findings**

- **F1: LOW, design.** `internal/planglyph/alphabet_test.go:162` checks only that an entry exists. An `alphabetCode` entry that leaves a function field nil, such as `resignWay` or `interfaceMethod`, passes the test and nil-panics on its first call (handle.go:89/316/360, resign.go:52/82/113, plangate.go:128). The board entry asks that "adding an alphabet without [its behaviour] fails the build's tests, not a run". A partial entry escapes that guard. Evidence: alphabet.go:22-45 (function-typed fields) and alphabet_test.go:162.
- **F2: NIT, consistency.** `internal/planglyph/handle.go:465`: the C# rejected-handle detail used to read `is not a C# glyph`. It now prints the raw alphabet id, `is not a csharp glyph`, and `is not a python glyph` for Python. No test asserts the old text (a grep for it finds nothing in internal/). Evidence: handle.go:465, and quarry glyph.go:17 (`CSharp Language = "csharp"`).
- **F3: LOW, design.** `internal/planglyph/handle.go:311-316`: under a python or csharp plan, a Create handle whose body is a path self glyph that only Go accepts (`plan:src/shapes/hexagon.py#`) parses through `ParseRef`'s Go self-glyph fallback (glyphref.go:30-31). Its head, such as `def side():`, is then sent to `quarry.Name` as a Go declaration, and the plan gets a Go naming error. This is the one remaining path where a non-Go alphabet's head is named as Go. The behaviour existed before the diff, but the focus asks whether any such path survives. Evidence: glyphref.go:30-31 and handle.go:316.
- **F4: LOW, design.** `internal/planglyph/handle.go:137`: `pythonRenameDeclaration` swaps the first whole-word match of the old name. A Rename whose old side comes from a dependency plan's ahead Create head (handle.go:196-198) can carry decorator lines. With a decorator that names the member itself, such as `@radius.setter\ndef radius(self, v):`, the decorator's word is rewritten and the `def` keeps the old name. quarry then mints the old id, so the handle canonicalizes to the member being renamed away. Resolved symbols are not affected, because quarry's Python signature starts at the keyword (quarry python.go:233-245). Evidence: handle.go:59-75 (search starts at 0 for non-`func (` signatures), handle.go:196-198 and handle.go:137.

**Tool calls**

1. `sed create.go:60-125` and a grep for `GlyphLanguage`/`createHandleResults`: the manifest did not cover `createHandleResults`' body or its guard, which item 6 needs.
2. `sed planglyph.go:296-312,380-404`: to confirm that `resolvePass` checks `GlyphLanguage` before it calls `createHandleResults`, which the manifest did not cover.

I created no throwaway repositories.
