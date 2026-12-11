## Batch 01-cells-key-name, attempt 1

Both cards were small and passed their gates on the first run.
The first gate run's cold fixer split two over-long comment lines (beamsetting.go and actions.go); keep comment lines under 120 characters.

Reads:
- `internal/stopclass/actions.go` lines 198-240: actionOrder and the start of actionTable, where a row is added.
- `internal/stopclass/stopclass_test.go` lines 120-160: TestDecide_ActionRows, the table of every row's verdicts.
- `docs/overview.md` lines 2519-2580: The autonomy-table block between the lym:autonomy-table markers.

## Batch 03-bouncer-hooks-split, attempt 1

The first gate run's cold fixer added `atHardCap` to the wanted states of every Bouncer test row whose round sits at the hard cap,
and wrote a round-1 review file in `TestBouncer_HardCapAwaitsOperator`, since `requireEscalationState` now reads `ReadEscalationFacts`, which needs a latest round.
`bouncer.go` and `wiring.go` ended exactly at their `fileLengthRatchet` entries (2412 and 1663), so no entry changed.
`wiring.go` holds one local `verdictFailingClosed` closure that both Bouncer hooks call, to stay at its entry.
Keep comment lines under 120 characters.

Reads:
- `internal/shedadapters/bouncer.go` lines 1705-1800: escalateRecording, atHardCap use, and awaitsOperator, where the hooks and the new at-hard-cap mark are read.
- `internal/shedadapters/escalation.go`: escalationHeader, escalationState and writeEscalation.
- `internal/shedadapters/escalationfacts.go` lines 14-130: EscalationFacts and ReadEscalationFacts.
- `internal/arbiterstop/extraround.go`: ExtraRoundOpen and AwaitsOperator.
- `internal/loomcli/wiring.go` lines 928-950: the shedrecipe.Env literal where the two Bouncer hooks are set.
