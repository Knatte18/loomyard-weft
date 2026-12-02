## Batch 01-yamlengine-area-moves, attempt 1

Cards 1 to 3 are committed and the batch gate passed.
A gate run's comment fixer reworded comments in the yamlengine and configengine files, with no code change.
Card 3 left the old template name in prose and test messages (`tapestry.yaml` in `internal/configcli/configcli_test.go`,
`internal/seatengine/engine_test.go`, `internal/loomcli/wiring.go` and `contracts/specs/llm-model-spec.md`), which Card 4 and Card 5 own.
`configengine.Spec.MovedAway` and `CrossMoves` default to empty; `configengine.MovedAwayName` answers the longest covering key.
`yamlengine.MoveBetween` returns `to` byte for byte when no leaf lands, so a header-only base file stays as it was.

Reads:
- `internal/yamlengine/move.go` lines 34-130: MoveKeys, whose per-entry rules MoveBetween repeats across two documents.
- `internal/configengine/layers.go` lines 240-340: MovedKeyIn, movedKeyError, refuseMovedKey and ValidateLocal.
- `internal/configengine/set.go` lines 58-75: The moved-key refusal loop in Set.
- `internal/configengine/layers_test.go` lines 619-751: TestValidateLocal's table and runner.
