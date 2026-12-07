# Scope guard: pin a package self glyph covering a subpackage init

Under a python plan, a package self glyph such as `shapes#` covers the symbols of a direct subpackage's own `__init__.py`, such as `shapes/geo/__init__.py`.
`pythonModuleHolds` already behaved this way, since the unit `shapes.geo` sits one dotted segment below `shapes`.
No test pinned it, and the doc comments said only that a package covers its modules.

## What changes

- The scope guard table in `TestGlyphChain_Python` gains a row in which `shapes#` covers a function created in `src/shapes/geo/__init__.py`.
  Each row may now name its own created symbol; the other rows keep the circle's perimeter method.
- The `ScopeGuard` doc comment states that a package self glyph also covers a direct subpackage's own `__init__.py`,
  and never a module inside a subpackage.
- The `pythonModuleHolds` doc comment states the same, and why: it compares units alone,
  and Python imports a direct subpackage as one of the package's modules.

## Design decisions

- The coverage stays as it is rather than being narrowed.
  `shapes.geo` is a member of `shapes` the way `shapes.circle` is, so a card that scopes itself to `shapes` plausibly owns it.
  Excluding it would need the symbol's file, which the unit comparison deliberately does without.
- The existing row `a subpackage of its package does not cover it` still pins that `shapes.geo#` does not reach up to `shapes.circle`.

## Merge danger

**Door:** two-way
**Blast radius:** planglyph
