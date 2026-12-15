# Card 8 — listener-mirrors-refusal

**Edit:**
- `internal/farmlisten#State`
- `internal/farmlisten#hub.control`
- `internal/farmlisten#State.DownReason`
- `internal/farmlisten_test#TestDownReason`

**Extends:**
- `internal/farmlisten/doc.go`

**After:**
- `5-farmwire-peer-fields`
- `7-farm-server-policy`

**Intent:**
D4: the listener mirrors the server's refusal cause with the time it was first reported.
`State` keeps the report as today in `Queue`, whose `Refusal` field card 5 adds, and gains `RefusedSince time.Time` (`refused_since,omitzero`).
`hub.control`, on a queue report, sets `RefusedSince` to now when the report's refusal is non-empty and differs from the one `Queue` held, keeps it while the same refusal repeats, and clears it once the refusal is empty; the record is written as today.
`State.DownReason` gains a case after the farm's own down causes: a connected farm whose last report names a refusal reads `the farm on <machine> takes no run of this hub since <RFC 3339 time>: <refusal>`.
The refusal text carries its own way forward from the server (card 7).
Placement in peer-placement-keep-off reads the same field.

`TestDownReason` gains a row: a connected farm whose queue report names a refusal gives that reason with its time.
The row adds well under a second to one tier0 run; the mirroring of a live server's refusal is pinned by card 10's tier1 test.

**ImpactSummary:** one new record field and one DownReason case; every reader of the state record keeps working, since the field is optional.
