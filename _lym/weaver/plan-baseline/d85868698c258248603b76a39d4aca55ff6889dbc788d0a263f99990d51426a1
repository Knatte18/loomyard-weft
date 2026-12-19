# Card 27 — loomshed-implementer-rule

**Create:**
- `internal/loomshed/implementerrules.go`
- `plan:internal/loomshed#implementerBlocks` -> `func implementerBlocks(this, active weaverengine.Implementer, begunBatches int) bool`
- `plan:internal/loomshed#TestImplementerBlocks` -> `func TestImplementerBlocks(t *testing.T)`

**Edit:**
- `internal/loomshed#implementerGuard`

**Uses:**
- `internal/loomshed/doc.go`

**After:**
- `24-loomshed-rig`

**Intent:** Move the busy-implementer guard's decision into a pure function (D2).

`internal/loomshed/implementerrules.go` (new) declares `implementerBlocks`: another implementer blocks this row only when it is not this row's implementer and holds at least one begun batch.
It makes no file call.
`implementerGuard` keeps its anchor check and its `weaverengine.Active` read in their order, passes a nil state as zero batches, and calls `implementerBlocks` where its condition stands; the refusal text is unchanged.

The guard is the one Webster and Weaver share through `implementerGuard`.
Darn-Write calls no such guard: `darnWrite.Call` has no implementer read, so the family has no Darn-Write rule to move, as `## Shared Decisions` records.

`TestImplementerBlocks` is a `tier0` table, `t.Parallel`, about 0.05 seconds in one `tier0` run.
Rows: this row's own implementer with begun batches; the other implementer with begun batches; the other with none.

**ImpactSummary:** One guard calls a new pure function; the refusals Webster and Weaver return are unchanged.
