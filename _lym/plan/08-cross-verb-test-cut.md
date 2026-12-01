# Card 8 — cross-verb-test-cut

**Edit:**
- `internal/fabricengine_test#anchors`
- `internal/fabricengine_test#TestCrossProduct`
- `internal/fabricengine_test#TestCloneHubReset`
- `internal/fabricengine_test#unwireJunctionsCase`
- `internal/fabricengine/livestate_doc_test.go`
- `internal/fabricengine#CorrIndexEntriesForTest`
- `internal/fabricengine#CorrIndexExactForTest`

**Delete:**
- `internal/fabricengine#CorrIndexForTest`

**Intent:**
The cross-verb live-state matrix runs every cell at two anchors, the root and `backend`, and is the package's most expensive test (`TestCrossProduct`, 7.5 s over 132 cells in `docs/research/speed/fabricengine-per-test-times-2026-11-07.md`).
What differs between the two anchors is the anchor join, whose rules the core now holds (cards 3 and 4, and the add and checkout rows of earlier parts), while each cell pins the destroy guards and the mutation oracle, which do not depend on the anchor (D4).
The root anchor is the shape `internal/hubforge` builds by default, so the package's other engine tests (add, remove, prune, cleanup, checkout, reconcile, unwire and pull on default hubs) run the root anchor's join, its `/_lym`-style exclude lines and its destroy guards on real hubs.
The `backend` anchor is the one the matrix alone runs, so `anchors` keeps `backend` and the matrix runs each cell once.
`unwireJunctionsCase`, which loops over the literal `{".", "backend"}`, iterates `anchors` instead.
`TestCrossProduct`'s and `TestCloneHubReset`'s doc comments drop "at both anchors", and `livestate_verbs_test.go`'s header comment drops "and both anchors"; the cell tally stays derived from the tables, so it needs no new number.
`livestate_doc_test.go`'s sabotage-proof table names its cells by (state, verb, anchor): each row naming the `"."` anchor names the same state and verb at `backend`, and the "further omissions per anchor" line speaks of the one anchor.

`export_test.go` loses `CorrIndexForTest`, a type alias no test names: it appears only in the signatures of `CorrIndexEntriesForTest` and `CorrIndexExactForTest`, which take `*corrIndex` directly instead, so their callers in `snapshot_integration_test.go` and `weftgit_unborn_warp_test.go` are unchanged.

The kept live-state cells keep asserting survival and the honest mutation record on every cell (D4); the interleaving tests are untouched.
The matrix stays tier1 and its time falls by about half.

**ImpactSummary:** test code only in `internal/fabricengine`: the live-state matrix runs one anchor instead of two with its docs re-anchored, and one dead test alias goes; no production code changes.

**Commit:** 8: fabric: run the live-state matrix at one anchor and drop dead test helpers
