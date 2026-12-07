# Pin a package self glyph covering a subpackage init in the scope guard

`py-self-glyph-subpackage-row` · Task · enhancement, quarry, webster · running · Friction-Reflect

## What was seen (board tidy, 2026-12-07)

The commit a76e88ffd states that no test row covers a Python package self glyph covering a direct subpackage `__init__.py`, and that the doc comments on `ScopeGuard` and `pythonModuleHolds` do not mention that case.

## Idea

Decide whether a package self glyph covers its direct subpackage `__init__.py`, add one row to the scope guard table test that pins it, and say so in both doc comments.