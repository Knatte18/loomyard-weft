# Scope guard: a Python module or package self glyph covers its symbols

Under a python plan, `ScopeGuard` reported a method created in `src/shapes/circle.py` as `scope-outside-plan`
for a card targeting the module `shapes.circle#`, and likewise for one targeting the package `shapes#`.
It covered a symbol through an exact target glyph or a target's path scope,
and a Python dotted module is no path.

## What changes

- `ScopeGuard` now also covers a symbol through its own glyph's unit.
  Under python, a module self glyph covers every symbol of that module.
  A package self glyph covers the package's own symbols and those of every unit one dotted segment below it.
  That includes a direct subpackage's own `__init__.py`: `shapes#` covers a symbol defined in `shapes/geo/__init__.py`,
  though that file is not directly in `shapes/`, because a unit comparison cannot tell a subpackage from a module.
  Modules inside a subpackage, such as `shapes.geo.square`, and anything deeper are not covered.
  No test row covers the subpackage `__init__.py` case,
  and the doc comments on `ScopeGuard` and `pythonModuleHolds` do not mention it.
- A renamed symbol with neither name among the targets is covered when each of its old and new sides is,
  by its file or by its glyph's unit.
- Each glyph alphabet decides unit coverage through a new `selfGlyphHolds` entry in `alphabetCodes`.
  Go keeps its file and directory scopes alone, and a C# namespace self glyph still covers nothing.
  The registry test fails when an alphabet leaves the entry unset.
- `TestGlyphChain_Python` no longer records the module and package self glyphs as known gaps: both expect no finding.
  A new row pins that `shapes.geo#`, a subpackage, does not cover a symbol of `shapes.circle`.
- The status-read tripwire's allowlist gains `pythonModuleHolds`.
  The scan matches its `glyph.Glyph.Unit` selector by name, and that selector reads no resolve status.

## Design decisions

- Units are compared as dotted text, with no mapping to a file.
  A module's file depends on its source root, and the symbol's glyph unit, which the delta already carries, needs none.
- A changed file the delta gives no symbol for is still judged by path alone,
  so a Python module self glyph does not cover a symbol-less edit to its own file.
  The `ScopeGuard` doc comment states this.
- `planparser.RefScope` and `RefFile` are unchanged: quarry's `UnitPath` gives a Python glyph no path,
  so a Python module covers no path there, as a C# namespace does.

## Merge danger

**Door:** two-way
**Blast radius:** planglyph
