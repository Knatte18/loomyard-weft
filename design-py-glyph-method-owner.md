# Python method Create and re-sign heads lose their class

`py-glyph-method-owner` · Note · bug

## What was seen

A python plan whose Create handle names a method, such as `plan:shapes.circle#Circle.draft` -> `def perimeter(self):`, canonicalizes to `plan:shapes.circle#perimeter`: the class is dropped, and the done-check fails once the method is built.
An Edit re-sign arrow on a method, `shapes.circle#Circle.scale` -> `def scale(self, by, about):`, is resign-head-mismatch for the same reason.

## Cause

`CanonicalizeHandles` and the re-sign naming build a `quarry.Declaration` with an Owner only for C#; a Python head carries no owner of its own, so quarry names it at module level.

## Work

- Pass the handle or glyph owner chain as the Declaration Owner for Python.
- Turn the two known-gap rows of `TestGlyphChain_Python` into clean rows.