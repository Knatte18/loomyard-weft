# Card 10 — circling-ways-forward

**Edit:**
- `internal/loomcli#acceptHeld` -> `func acceptHeld(deps circlingDeps) (held bool, cause, fix string)`
- `internal/loomcli#circlingVerb`
- `internal/loomcli#finalizeCirclingVerb`
- `internal/loomcli#circlingWayFull`
- `internal/loomcli#circlingWayFinalizeFull`
- `internal/loomcli#circlingWayExtraRound`
- `internal/loomcli#TestCirclingVerb_Refusals`
- `internal/loomcli#TestWiring_SeamsReadConfigAndRecordsOverAPairHub`
- `internal/arbiterstop#RoundHeld`

**Uses:**
- `internal/loomcli#circlingFake`
- `internal/loomcli#circlingFake.deps`
- `internal/loomcli/doc.go`
- `internal/arbiterstop/doc.go`
- `plan:internal/beamsetting#AutonomyCellsKey`
- `plan:internal/stopclass#Reading`

**After:**
- `8-cells-move`

**Intent:**
The refusal of a held accept names one of three ways forward, and never a change of level (D2).
`acceptHeld` returns, beside whether the accept is held, its cause and the operator's fix:
- the level did not read: the cause names it and the refusal of the value, or that the lym log names the cause, as `acceptHeld` words it today; the fix is to fix the `beam.autonomy` value the cause names;
- the level read but an override place did not: the cause names the place from `reading.Unread` and that the cell then answers its narrowest verdict; the fix is that place's way forward;
- the level read and every place read: the cause names the override `beam.autonomy_cells.accept-held@<level>`, the full key rendered with `configengine.KeyName`, and its source from `reading.Overrides`;
  the fix is that the operator unsets or changes that override with the write that lands in its source: `lym config beam --layer default --unset autonomy_cells.accept-held@<level>` from the prime worktree for the prime's Bolt file, else `lym config beam --unset autonomy_cells.accept-held@<level>` in the beam's worktree.
After card 8 no shipped cell of `accept-held` reads `held`, so these three are the only ways a read level holds the accept.
`circlingWayFull` and `circlingWayFinalizeFull` keep the continue or fix-and-resume step and the hold with its `[operator] held` line, and end with "the accept passes once the operator <fix>" in place of "an accept passes once beam.autonomy reads a level whose verdict for it is not held".
`circlingVerb` and `finalizeCirclingVerb` render the cause in place of "at the run's beam.autonomy <level>".
The old text was searched with `grep -rn "reads a level whose verdict" internal`; only `circling.go` holds it.

`circlingWayExtraRound` no longer says the round at the hard cap is the operator's: without an open extra round, it names `lym loom circling accept <slug>` where the `accept-held` row lets the caller accept, the hand-on only where that row reads held, and, below the hard cap, `lym loom circling continue <slug>` without `--extra-round`.

`RoundHeld`'s hold note, which after card 8 holds a round only under an `accept-held@full` override or an unread override place, no longer names a settle the round cannot take:
its way forward says the operator changes what holds the `accept-held` cell, the override or the place `lym beam autonomy` names, then settles the round, and lifts the hold with `lym tender resume <slug>`.

Tests (D2, D9 acceptance).
`TestCirclingVerb_Refusals` (tier0) wants the override row's refusal to name `beam.autonomy_cells.accept-held@full`, its source and the unset that lands there, an unread-place row's to name the place and its fix, and the unread-level rows' to name the `beam.autonomy` fix; none names a level to set.
They add under 0.1 seconds to one tier0 run.
`TestWiring_SeamsReadConfigAndRecordsOverAPairHub` (tier1) extends its circling accept steps over the pair's real files, after its step over an unread input:
- the existing step "CirclingAcceptRefusesOverAnUnreadInput", whose beam.yaml holds `autonomy: maybe`, also wants the refusal to name the fix of the `beam.autonomy` value;
- a step with the pair's beam.yaml holding `autonomy: full` and the Bolt beam.yaml holding `autonomy_cells: {accept-held@full: held}` wants the accept refused naming that override and `--layer default`;
- a step with the pair's beam.yaml holding `autonomy: full` and a Bolt beam.yaml that does not parse wants the accept refused naming the Bolt file and its fix, the pair's own file deciding the level so the level still reads;
- a last step, the Bolt beam.yaml restored and the pair's beam.yaml holding `autonomy: full`, with a round-1 ledger holding one open BLOCKING entry in the format the shedadapters ledger reader parses, wants the accept to pass and record the decision.

**ImpactSummary:** the circling accept refusal, its three way-forward texts in loomcli and the arbiter's hold note, with one helper's results widened; only the held and closed-extra-round branches' wording changes.
