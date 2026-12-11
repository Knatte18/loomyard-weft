---
round: 2
focus:
  - "Check `internal/loomcli/wiring.go` against its ratchet entry in `cmd/lym/filelength_test.go`: the file must not exceed the entry, and the `GuardCommand: guardCallSource(fabricengine.ConfigDirs(location))` line must remain in the `shedrecipe.Env` literal. Settle whether `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` passes on the committed tree."
  - "Compare the `//lym:only` markers on `TestCLIForm_EveryCommand` (`cmd/lym/clitree_test.go`) and `TestOverview_RealFilePassesCheck` (`internal/pattern/overview_test.go`) with the markers at the merge base `5199821a`. Settle whether any gate key declared in `internal/gateslot/template.yaml` that ran either test at the merge base now skips it."
  - "Read `pattern/PATTERN-test-speed.md` (Gate keys table and the `Slow checks carry //lym:only` section) and `pattern/PATTERN-gate-slot.md` (the list of `verifytree.Verify` sites) against the diff. Settle whether each states the `darn-guards` key and the Darn-Write guard pass (`<row> guards gate`) accurately."
  - "Read `guardsNoteFormat` in `internal/loomcli/gatefixer.go` against the `gatefix-body-darn` stencil's `fix_gate` instruction. Settle whether a guard fixer runs both the guard call and the row's own gate call before it replies."
  - "Read `rowWrap.guarded` in `internal/gatefixer/rowgate.go` together with `rowStore.budget` in `internal/gatefixer/rowstore.go`. Settle whether the loop that spawns guard fixers has a bound when fixers end interrupted."
  - "Read `resolveGuardsGate` in `internal/shedrecipe/entries_gatefixer.go` against the run-time refusal path in `internal/gatefixer/rowgate.go`. Settle whether a refused `env.GuardCommand` read during row construction treats the optional guard pass the same as a refusal during a run."
  - "Read `_lym/landing/summary.md` (the opening claim about narrowing, the Markers bullet and the Merge danger blast radius) and the doc comment of `TestCrossCompileLinux` in `cmd/lym/crosscompile_test.go` against the diff's markers. Settle whether each states what the committed code does."
---
