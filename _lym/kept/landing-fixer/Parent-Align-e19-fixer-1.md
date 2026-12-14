verdict: fixed

## Parent changes

- Recurring notes (`internal/boardengine/recur.go`, `internal/dobbyengine/recur.go`, `internal/beamcli/dobbydeps.go`, `internal/boardcli`, the `file-recurring` row in `internal/stopclass/actions.go` and its line in `docs/overview.md`): no decision of the record touches the board's note filing or the action table; `holdReexec` in `internal/beamcli/dobbydeps.go`, which D1 names as the model for the re-exec hold, still exists unchanged. No conflict.
- Rust as a farm language (`internal/farmlisten/rust.go`, `cargolock.go`, `internal/farmserve/rust.go`, `internal/farmwire`, `internal/langtable`, `docs/rust-hub.md`, `docs/languages.md`, `docs/gate-farm.md`): D3 reads the farm listener's state record through `farmlisten`, and this part builds no panel that reads it; the state record's format is unchanged by the parent. No conflict.
- Gate changes (`internal/gatecli` change reach, guard scan, card tiers, steps doc, nextest; the `--guards` line in `docs/overview.md`): they change how tests are chosen and run, not what the record decides. No conflict.
- Tented mail to an orch of the sender's own hub (`internal/creelengine/tenting.go`, `PATTERN-agent-addressing`, `PATTERN-tent-exits`, `PATTERN.md`, `docs/overview.md`): D2's bound rests on tenting keeping a run's agent from loopback addresses, which this change leaves as it was; it widens creel mail only. No conflict.
- Plan-ahead mark write retry (`internal/loomcli/aheadwiring.go`), shed transient classes (`internal/shedtransient`, `internal/shedengine/transient.go`), the board-tidy stencil line and the file-length ratchet lowering for `internal/boardcli/cli.go` and `internal/boardengine/store.go` (`cmd/lym/filelength_test.go`): outside every decision of the record. No conflict.
- The merge built cleanly: `go build` and `go vet` pass on `cmd/lym` and every package of the part, and `lym gate test` passes at tier0 (1058 passed, 35 skipped) and tier1 (1014 passed) over `internal/hubview`, `internal/viewcli`, `internal/viewconfig`, `internal/hubgeom`, `internal/machinecli`, `internal/configreg`, `internal/lymdirs` and `cmd/lym`, with `internal/heddleengine` at tier0 too.

## Fixes
