---
round: 1
focus:
  - "`pythonModuleHolds` and `selfGlyphsHold` (internal/planglyph): check which units a package self glyph holds against how quarry spells Python units, including symbols declared in a package's `__init__.py`, a one-segment module, nested classes and members, and the same dotted unit under two source roots."
  - "`selfGlyphsHold` call sites in `ScopeGuard`: check each delta disposition (renamed, created, deleted, modified) for the ids and files it passes, including a modified symbol with several files and the interaction between file-scope coverage and unit coverage when only one of them covers each side of a rename."
  - "Target parsing in `selfGlyphsHold`: check how `resolveKeyFor` and `planparser.ParseRef` treat handles, plain file paths, file self glyphs and directory targets under python, and whether any of them is read as a unit it does not name."
  - "The board entry asks that the choice (module unit mapped to a path, or covering no path) be stated in the scope guard contract: read the contract as the diff leaves it, and look for other places that state it (specs, docs, `planparser.RefScope`/`RefFile` comments) and for other consumers of those two functions that share the cause the entry names."
  - "The change description: check each claim against the diff, including the statement about `planparser.RefScope` and `RefFile` against the entry's account of them, and check its Merge danger door and blast radius."
  - "The `Loosened-Check:` trailer and the status-read allowlist entry: check that the named cause covers the loosening."
---
