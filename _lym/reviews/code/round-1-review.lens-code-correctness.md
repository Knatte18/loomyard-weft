```yaml
lens: code-correctness
outcome: reported
```

Lens code-correctness: I traced each function and branch the diff adds or changes with concrete inputs.

**Per function or branch, the case I ran, and the result:**

- `pythonModuleHolds`, equal units. Target `shapes.circle#`, member `shapes.circle#Circle.perimeter`: true. Correct.
- `pythonModuleHolds`, package one level up. Target `shapes#`, member `shapes.circle#X`: the cut gives `shapes`, so true. Correct.
- `pythonModuleHolds`, subpackage. Target `shapes.geo#`, member `shapes.circle#X`: false. Target `shapes#`, member `shapes.geo.square#X`: the cut gives `shapes.geo`, so false. Correct; the subpackage rule holds.
- `pythonModuleHolds`, one-segment member. Target `shapes#`, member `tool#f`: the cut is -1, so false. Target `tool#`, member `tool#f`: true by equality. Correct.
- `pythonModuleHolds`, a symbol in a package's `__init__.py`. Quarry gives `shapes/__init__.py` the unit `shapes`, as its `docs/glyph.md:73` states. Target `shapes#` holds it by equality; target `shapes.circle#` does not. Correct.
- `pythonModuleHolds`, nested owner chain. Member `shapes.circle#Outer.Inner.m`: only the unit is compared, so `shapes.circle#` holds it. Correct.
- `pythonModuleHolds`, the same dotted unit under two source roots, such as `src/shapes/circle.py` and `lib/shapes/circle.py`, both `shapes.circle`. The self glyph holds symbols of both. This follows unit semantics: the target names the unit, not a file. Not a defect.
- `noUnitHold`, Go and C# plans: false for every input. Go keeps its path scopes and C# covers nothing, as before. Correct.
- `selfGlyphsHold`, empty `ids`: false. It never occurs anyway, since every call site passes at least one id. Correct.
- `selfGlyphsHold`, plan language `none` or unrecognized: `GlyphLanguage` is false, so false. Correct.
- `selfGlyphsHold`, target parsing:
  - A plain path target such as `src/shapes/circle.py` or `src/shapes` has no `#`, so `ParseRef` errors and the target is skipped.
  - The file self glyph `src/shapes/circle.py#` is refused by the Python alphabet (`/`). It falls back to a Go self glyph with `Lang` Go, which the `self.Lang == member.Lang` check rejects. The path scope still covers it.
  - A handle `plan:shapes.circle#` has its body stripped by `resolveKeyFor` and is kept as a self glyph.
  - A member handle `plan:shapes.circle#area` is not a self glyph and is skipped.

  All correct.
- `selfGlyphsHold`, an id the plan alphabet cannot parse. A Go-file id `internal/x#Foo` under python: the Python parse fails and the Go fallback is not a self glyph, so the error path returns false. Correct.
- `selfGlyphsHold`, an id that parses as a self glyph: false. Correct.
- `selfGlyphsHold`, nil plan: `plan.GlyphLanguage()` would dereference nil and panic, where the old path tolerated a nil plan through `RefMember` and `RefScope`. No caller passes nil (grep: none, and `postbatch.go:108` carries a loaded plan). This is the trust-the-caller case, so no finding.
- `ScopeGuard` renamed branch. `ids` is `{From.ID, To.ID}`. Both held by self glyphs: covered. Both covered by path scopes: covered. Covered only when the two methods mix: see F1.
- `ScopeGuard` created and deleted branches: `ids` is `{s.ID}`. Correct.
- `ScopeGuard` modified branch with several files. The case is `a/b.py` beside `a/b/__init__.py`, both minting `a.b`. `ids` is `{m.ID}`, and every file of one id shares its unit, so one unit check covers all the files. Correct.
- `ScopeGuard` file-level loop: unchanged. A symbol-less edit to `circle.py` under the target `shapes.circle#` is still reported, as the contract states. Correct as documented.
- `codeOf` on any alphabet the parse can return: the Go, C# and Python entries all set `selfGlyphHolds`, so no panic. Correct.

**Findings**

- **F1 — LOW, design.** Location: `internal/planglyph/scope.go#ScopeGuard`, the `report` closure at `scope.go:69`.
  - Summary: a renamed symbol whose sides are each covered, but by different kinds of target, is still reported. Example: a cross-module rename from `shapes.circle#Circle.x` (`src/shapes/circle.py`) to `shapes.square#Square.x` (`src/shapes/square.py`), with the cards targeting `shapes.circle#` and `src/shapes/square.py`.
  - Trace: `symbolFilesCovered` fails because no path scope covers `circle.py`. `selfGlyphsHold` fails because `To` is in `shapes.square`, which no self glyph holds. So `report` emits a `scope-outside-plan` finding for a rename that the cards cover on both sides.
  - Evidence: `scope.go:69` combines the two checks with `||` per symbol, never per side. The new contract line at `scope.go:48` states the rule but does not say mixed coverage fails.
  - Impact: an informational false positive only.

Tool calls:
1. A grep for nil-plan callers of `ScopeGuard` and for the type of `postbatch.go`'s `Plan` field. My context lacked whether any caller passes a nil plan, which decides whether the panic path in `selfGlyphsHold` is reachable.

I created no throwaway repository.
