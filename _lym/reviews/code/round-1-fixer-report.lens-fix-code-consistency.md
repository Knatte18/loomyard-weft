```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the change set for agreement with its surroundings (lens fix-code-consistency).

**Findings whose set I left unchecked:** none. I searched the sets for F1, F2, F3, F4 and F5; F5 was checked against the `doc.go` operation list and signatures already in context.

1. **LOW**: `internal/yamlengine/layers.go:166` (F2). A twin of the unshaped-only value rule was left unqualified in `internal/configcli/doc.go:76-77`.
   - It says: "Keys under a declared open map (`configreg.Module.OpenMaps`) add or rewrite one entry. A value whose first non-blank character is `{` or `[` writes the entry as a YAML flow mapping or list."
   - `--set` reaches `SetSparse` with shapes (`internal/configengine/set.go:242`, per the review).
   - Under a shaped map, a text value starting with `[` stays a string (`set.go` `setShapedValue`, `case shape.Text`).

2. **LOW**: `internal/yamlengine/set.go:103` and `:32-33` (F4). The `SetSparse` docstring, which is the twin of the "known" rule, was left as it was.
   - `layers.go:162-163` says: "A key is known when the template holds it as a leaf or a list. A key lying under a declared openMaps path P is known as P.<name>."
   - It omits the declared open map's own path. `unknownKeys` accepts that path (`isOpen`), and F4 has just added it to `SetValues` and `SetResult.Unknown`.

3. **LOW**: `internal/kwinplace/doc.go`, the new line "A window with a home keeps it, also when it passed that home because it was full."
   - The sentence is unqualified, but the same package doc says `Flow.RecordMovedHomes` records a window standing in a tile of another desktop "as homed there".
   - `updatePlaces` also rehomes windows moved by hand (`places.go:295-309`).
   - The sentence is true only of the placed window during its placement, and it does not say so.

The other sites I checked agree with the change: the `finishRun` re-entry claim against `resume.go` and `state.go`, and the `internal/reedcli/retile.go` help text on homes.

Tool calls:
- grep for home-claim wording across the repo: my context held only the `kwinplace` files.
- grep for open-map value, "known" and `wholeEntries` wording: sites outside the files already read.
- grep for re-entry and rung claims: only part of `run.go` was in context.
- grep around `configcli/doc.go` and the `reedcli/retile.go` help: neither was in context.
- grep around `resume.go:393`: not in context.
