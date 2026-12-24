# Correct comments that the code contradicts

A pilot rewrite of the repository's comments flagged a number of them as possibly contradicting the code.
This change corrects comments and docstrings that are false; no code line changes.

- `internal/kwinplace`: when a window takes or keeps a home desktop, how long the script lock is held,
  when a new window can show on another desktop, and what a `Retile` error means for windows already placed.
- `internal/weaverengine`: what `Reset` changes before it refuses, how `runVerify` treats budget-only failures,
  which rung each verify fixer runs on, and which `RunDeps` seams may be nil.
- `internal/yamlengine`: which keys are known, which value forms an open map takes,
  which layer operations share the unit rule, and when `FollowTemplate` descends into a unit.
- `internal/configcli`: for an open map with a shape, the shape decides the form each value is written in;
  without one, a `{` or `[` value writes a flow mapping or list.
- `internal/discussionparser`: writing a carry-over entry can add or drop the blank line before it.

To check by hand:

- The paragraph of `internal/kwinplace/doc.go` on which desktop a window takes as its home may still be incomplete.
  Compare it with the code that records and keeps homes.
- The `SetSparse` docstring in `internal/yamlengine/layers.go` states what an open-map value is written as,
  with and without a shape.
  Check that the shaped cases match the code, since a shape can override the `{` or `[` rule.

## Merge danger

**Door:** two-way
**Blast radius:** documentation
