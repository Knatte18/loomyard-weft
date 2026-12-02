# Card 1 — yamlengine-area-moves

**Create:**
- `plan:internal/yamlengine#AreaLeafMoves` -> `func AreaLeafMoves(document []byte, prefix []string, area, newArea, scalarLeaf string) (map[string]string, error)`
- `plan:internal/yamlengine#MoveBetween` -> `func MoveBetween(from, to []byte, moves map[string]string) (movedFrom, movedTo []byte, changes []Move, err error)`
- `plan:internal/yamlengine_test#TestMoveBetween` -> `func TestMoveBetween(t *testing.T)`

**Extends:**
- `internal/yamlengine/doc.go`

**Uses:**
- `internal/yamlengine#MoveKeys`
- `internal/yamlengine#Move`
- `internal/yamlengine#removeKey`

**Intent:**
Add the two YAML primitives the cross-module move (D2) runs on, in `internal/yamlengine/move.go`.

`AreaLeafMoves` expands one area entry to a leaf table over `document`, under the mapping `prefix` leads to (one key per level, as `MoveKeys` takes it).
`area` and `newArea` are dotted paths relative to that mapping; an empty `area` names the mapping itself.
Each leaf the document holds under `area` maps to the same leaf path under `newArea`: a leaf is any non-mapping value, a sequence included, and a flow mapping is walked like a block one.
When the value at `area` is itself a non-mapping value, null included, it maps to `newArea + "." + scalarLeaf`, or to `newArea` when `scalarLeaf` is empty.
An absent area, or no mapping at `prefix`, returns an empty table.
This is what D2's leaf-by-leaf rule needs: `MoveKeys` judges a whole entry (`internal/yamlengine/move.go:93-99`), so the area entry is expanded first and `MoveKeys` runs over the leaves, an old leaf whose new path is set dropped and every other leaf moved, even when the new area holds other leaves.
In one document, as a settings block, the caller passes the expanded table to `MoveKeys`; `removeKey` already removes a parent mapping a move leaves empty, so `{tapestry: {}}` never stays behind.

`MoveBetween` moves leaves from one document to another, for the file pass, where the old and new module live in two files.
`moves` maps old dotted paths in `from` to new dotted paths in `to`, both from the root.
It follows `MoveKeys`'s rules per entry: the value and its comments move, missing mappings on the new path are created in block style, a null old leaf is dropped, an old leaf whose new path `to` already holds is dropped, and a parent mapping left empty in `from` is removed.
It returns both documents and the changes sorted by old path; a `from` with no old leaf comes back byte for byte with `to` unchanged and no change, and an emptied `from` comes back as zero bytes, as `MoveKeys` returns an emptied document.
An absent or empty `to` starts as an empty mapping.
A document that does not parse, or a non-mapping value on a new path in `to`, is an error.

`TestMoveBetween` is one new tier0 table test for both functions, since no existing test covers a move across two documents.
Rows: an area expanded over a file holding nested leaves and a list leaf, moved into an empty `to`; the same into a `to` already holding one of the leaves (that leaf dropped, the others moved, the new value kept); a scalar area with `scalarLeaf` `model` lands at `<newArea>.model`; a null leaf is dropped; an emptied `from` returns zero bytes; and a block-prefixed `AreaLeafMoves` over a flow mapping such as `{loom: {discussion: {max_bounces: 0}}}` whose table, passed to `MoveKeys`, leaves no empty `loom` mapping.
Expected values are literals.
The test adds under 0.2 s to one tier0 run.

**ImpactSummary:** Additive: two new exported functions in yamlengine, no existing caller changes.
