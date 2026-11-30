# Implementing batch 03, dropping fabric tests' imports above fabric

The card held that the live-state clone-reset row needs only `CloneHub`, since its effect check reads only the board directory.
The matrix also fails any removal outside the row's permitted roots, and the unwired rebuild leaves the old hub's wiring removed,
so the row now permits those paths (recorded as a loosened check).
The gate's failure report cut the list at seven lines, so the links showed only on a second run.

The card also puts asserting helpers in `internal/testkit/fabrickit`,
while `PATTERN-test-isolation` says a kit asserts nothing beyond its own setup, with named exceptions that do not include it.
The card was followed.
