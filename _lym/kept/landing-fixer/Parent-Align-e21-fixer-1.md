verdict: fixed

## Parent changes

- `internal/loomcli/wiring.go` (GuardCommand added, the RunScratchDir comment dropped): no conflict with the record; the merge kept the task side's comment, which put the file one line past its ratchet, fixed below.
- `internal/dobbyengine/tidy.go` (one upkeep gate call in place of a list): no conflict; `tidyRemovesNotes` still asks `stopclass.Decide` for `tidy-remove-note` in the task's new reading form.
- `internal/landingshed/finalize.go` (gate narrowing moved to `finalize_narrowing.go`): no conflict; D8's `configChangeNotice` exclusion of `beam.autonomy_cells` keys stands.
- `internal/testkit/envkit/envkit.go` and `internal/shedrecipe` (GuardCommand and gate-fixer entries): no conflict; the env keeps D2's two Bouncer hooks beside the new field.
- `internal/autonomyengine/module_test.go` (chase and sweep stepping helpers merged): test mechanics only, no conflict with D9 or D3.
- `docs/overview.md` (package lines for beamcli, loomcli, strandbroker, creel, lymtemp, tenting; Friction-Reflect wording): no conflict with D11's Autonomy section.
- `cmd/lym/filelength_test.go` (ratchets for finalize.go and lifecycle.go, darn-guards scope): no conflict; the task's own dobbydeps.go entry stays.
- Remaining parent commits (strand broker, tenting policy, Bolt realign, gate scopes, Friction-Reflect row removal, kwinplace, lymtemp, reed identity): outside the record's decisions; no conflict.

## Fixes

- 98ac167d2 Drop the scratch-dir comment the parent removed from the loom wiring: `internal/loomcli/wiring.go` back to 1663 lines, so `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` passes at tier0.
