```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the fix's change set.

**1. MEDIUM: `holdBuildSlot` in `internal/gatecli/redfirstcheckout.go` sets `GateKey` on a non-tier holder**
The new holder passes `GateKey: c.request.gate`, but the field's contract says it is empty for such a holder.
Evidence: `internal/gateslot/pool.go`, `Holder.GateKey`: "empty for a call with none or a holder that is no tier run". `internal/gateslot/doc.go`, as changed, lists this build among the non-tier holders. `chooser.go:178` and `:280` carry a holder's `GateKey` into queue run-time estimates.

**2. LOW: `internal/gateslot/tiers.go` (`TiersValue`) changed when the value is `none`, and sibling comments still state the old rule**
A hub with a language scoper and no tiers now renders the language line, not `none`. Only `loom-template-plan.md` was updated.
Still saying "none when no tier is declared":
- `internal/loomengine/plan.go:85`
- `internal/websterengine/render.go:128`
- `internal/websterengine/render.go:198`
- `internal/websterengine/beginbatch.go:108`
- `internal/websterengine/recoverbatch.go:86`

Outside my lens: with tiers declared and `scoper: none`, `TiersValue` still renders `- language: none`. The fix did not change that.

Tool calls:
- grep of contracts, internal, docs and pattern for the `none` rule, slot-holder and fails-to-load wording: my context did not show these sibling sites.
- `pool.go` `Holder` fields and a grep of `.GateKey` readers: my context did not show the field's contract.

No throwaway repositories created.
