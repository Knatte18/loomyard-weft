## Batch 01-root-rig, attempt 1

Every root-package fake engine, reed and pane wrapper now lives in internal/shuttleengine/fakes_test.go; look there, not in the per-area test files.
bareEngine hides all optional capabilities: backgroundWakeEngine{bareEngine{e}}, clearlessPasteEngine{bareEngine{slash}, slash},
parserlessPasteEngine{clearlessPasteEngine{...}} (adds back ClearInputSequence through the embedded rig field).
The card gate's cold fixer added commit 76a393046, which wraps two over-long comment lines in fakes_test.go: keep comment lines under 120 characters.

Reads:
- `internal/shuttleengine/fakes_test.go` lines 20-135: fakeReed fields
- `internal/shuttleengine/fakes_test.go` lines 328-545: fakeEngine fields and methods
- `internal/shuttleengine/fakes_test.go` lines 1715-1730: bareEngine, followed by the moved engines, reeds and pane scripts to the end of the file
- `internal/shuttleengine/fixture_test.go`: newFixture, its options and liftClock

## Batch 02-root-gate-rules, attempt 1

The gate decisions now live in internal/shuttleengine/gaterules.go and the waiting turn-end choice in turnendrule.go, each with its table test.
wait.go is 2127 lines, and its ratchet entry in cmd/lym/filelength_test.go matches.
Card 2's gate cold fixer raised the shuttleengine test-count baseline (565 against 558 at the merge base); card 9 still has to meet its own line and test bar.
A card gate does not run the ratchet test: run it by name with lym gate test --tier 0 ./cmd/lym after editing an entry.

Reads:
- `internal/shuttleengine/gaterules_test.go`: TestGateRules: boundary step, held re-prompt bound, entry declaration, states, result problems and recheck spacing
- `internal/shuttleengine/turnendrule_test.go`: TestChooseTurnEnd: every gated, files, recorded and past-bound combination
- `internal/shuttleengine/gate_list_test.go` lines 138-402: TestGateList_FinalArrivalAtFailingPassOnCapEntry, TestGateList_FinalReports and offBeforeLive
- `internal/shuttleengine/gate_terminal_test.go`: the MayHold and Terminal gate tests and gateFindingsPath
- `internal/shuttleengine/waiting_test.go` lines 104-236: the gated waiting turn-end test and the outstanding-background-work table
