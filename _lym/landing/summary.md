# Scope guard: a Python module or package self glyph covers its symbols

Under a python plan, a card targeting `shapes.circle#` saw a method it created in `src/shapes/circle.py`
reported by `ScopeGuard` as `scope-outside-plan`, and so did a card targeting the package `shapes#`.
`ScopeGuard` covered a symbol only through a target's path scope,
and a Python dotted module is no path, so a module or package self glyph covered no symbol at all.

## What changes

- `ScopeGuard` now also covers a symbol through its own glyph's unit.
  Under python, a module self glyph covers every symbol of that module,
  and a package self glyph every symbol of a module directly in that package, never one of a subpackage's module.
  This mirrors a file target and a Go package target, which covers files directly in its directory.
  A renamed symbol is covered this way only when both its old and its new glyph are.
- Each glyph alphabet decides this through a new `selfGlyphHolds` entry in `alphabetCodes`.
  Go keeps its file and directory scopes alone, and a C# namespace self glyph still covers nothing.
  The registry test now fails when an alphabet leaves the entry unset.
- `TestGlyphChain_Python`'s scope guard rows for the module and package self glyphs no longer record a known gap:
  both now expect no finding.
  A new row pins that a subpackage's self glyph, `shapes.geo#`, does not cover a symbol of `shapes.circle`.

## Design decisions

- The unit is compared as dotted text, with no mapping to a file.
  A module's file depends on its source root, which the scope guard does not know and would have to read from disk.
  Comparing the symbol's glyph unit, which the delta already carries, needs neither.
- A file the delta gives no symbol for is still judged by path alone,
  so a Python module self glyph does not cover a symbol-less edit to its own file.
  The `ScopeGuard` contract says so.
- `planparser.RefScope` and `RefFile` are unchanged: a Python glyph's unit already maps to no path there,
  so they already treat a Python module like a C# namespace, covering no path.

## Merge danger

**Door:** two-way
**Blast radius:** planglyph
