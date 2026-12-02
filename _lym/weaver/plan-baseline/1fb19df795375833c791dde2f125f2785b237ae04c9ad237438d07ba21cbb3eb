# Card 10 — batten-run-seed-moves

**Edit:**
- `internal/battencli#prepareRunSettings`
- `internal/battencli#TestPrepareRunSettings`

**Uses:**
- `internal/configreg#MoveRunSettings`
- `internal/configreg#LayerRunSettings`
- `internal/configreg#PrepareRunSettings`

**Intent:**
Let a run's seed read an entry or profile an older build wrote with old cross-module names (D4).
`prepareRunSettings` runs the task's settings and, when the task names a profile, that profile's recipe block through `configreg.MoveRunSettings` before it calls `configreg.LayerRunSettings` or `configreg.PrepareRunSettings`, writing nothing back; an entry holding `tapestry.implementer` then seeds `jacquard.implementer`, and one holding a moved in-module key seeds its new name instead of being Stuck.
The board's own write, `validateRunSettings`, keeps refusing the old name (Card 6), so this read path is the only one that moves; it lets through only names a registered module's move table maps, and every other check still runs on the moved block.

`TestPrepareRunSettings` (tier0) gains two rows: a `tapestry` task whose settings hold `{"tapestry": {"implementer": "weaver"}}` with no profile returns a `jacquard` document `implementer: weaver\n`, and the same with profile `light`, from the row's own `profilesYML` holding `light: {tapestry: {jacquard: {plan: {max_bounces: 1}}}}`, returns a document that parses to `{implementer: weaver, plan: {max_bounces: 1}}` (acceptance).
The row "a moved task key is Stuck naming both full names and no way forward" flips: its old key is moved, so the row asserts the moved document instead.
The rows add under 0.05 s to one tier0 run.

**ImpactSummary:** A run's seed moves old names in memory before its checks; the board write path is unchanged.
