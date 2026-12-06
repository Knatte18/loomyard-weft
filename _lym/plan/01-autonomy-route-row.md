# Card 1 — autonomy-route-row

**Create:**
- `plan:internal/stopclass#ActionAutonomyRoute` -> `const ActionAutonomyRoute Action = "autonomy-route"`

**Edit:**
- `internal/stopclass#actionOrder`
- `internal/stopclass#actionTable`
- `internal/stopclass_test#TestDecide_ActionRows`
- `docs/overview.md`

**Uses:**
- `internal/stopclass/doc.go`
- `internal/orchengine#TestOverviewAutonomyTable_MatchesTheRenderer`

**Intent:** Add the `autonomy-route` action row the reroute of D3 and the module's dispatch of D1 ask.
`ActionAutonomyRoute`'s doc comment says it is routing a run's post or a dobby line to the autonomy module of the run's own dobby, in place of the orch.
Its `actionTable` row reads `off: VerdictNone, halts: VerdictLym, full: VerdictLym, unread: LevelFull`,
with the text "route a run's post or a dobby line to the autonomy module of the run's dobby, which mails the orch the item's instruction".
The unread column is `full`: routing to the module grants nothing, since the module reads each item's own row with that row's unread column.
Append the action to `actionOrder` after `ActionTriageAgentSkip`.

`TestDecide_ActionRows` (tier0) gains one row for the action: none, lym, lym, and the unread level answering lym.
The row adds no measurable time to one tier0 run (under 0.01 seconds).

`stopclass.RenderActions` renders every row, and `TestOverviewAutonomyTable_MatchesTheRenderer` compares `docs/overview.md`'s autonomy block with that rendering,
so add the rendered row to the block between its markers in `docs/overview.md`, in row order.
`RenderActionsAt` leaves the row out at every level, since its verdicts there are none or lym, so `TestRenderActionsAt` and the orch's per-level text are unchanged.

**ImpactSummary:** One new table row; no existing row changes; the overview's rendered table gains its line and every per-level rendering is unchanged.
