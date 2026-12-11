# Gate fixer reply 1

Every listed failure is fixed; `lym gate test --gate darn-write` passes (tier1 and tier0, 0 failed).

## Fixed

- `cmd/lym.TestCLIForm_EveryCommand` (`lym batten run` Long over the 2000-byte cap):
  the Command-row and Land paragraph of the `run` Long in `internal/battencli/cli.go` is condensed;
  the per-row settings and the window-reopen rule it dropped are already in the battenshed package doc, which the page now points to.
- `battencli.TestWire_EverySeamFilled` (`Land.FrictionHandOff.Lock.Sleep` nil):
  added to envkit's `nilLegal`, as `Land.LandLock.Sleep` is; a nil `PrimeLock.Sleep` is a documented default and the land poll never reads it.
- `TestBattenIntegration_Rows/CommandRows/...EverySwitchOn` (no `close_window_command` marker):
  the test now also steps the Close-Window row, which follows Run-Shed, from a resume at that row.
- `TestBattenIntegration_Rows/FourRowRun/...` tapestry and darn (Close-Window ran where Land was expected):
  the test now steps Close-Window, asserting it Done, before the Land step.

## Fixed beyond the report, surfaced once envkit was in scope

Editing envkit brought its own tests into the gate. They failed on the earlier friction hand-off commit, not on these edits:
- `envkit.TestFullEnv_FillsEverySeam`, `TestNilSeams_ReportsExactPaths`, `TestNilSeams_SkipsNilLegalPaths`: `FullEnv` now fills `Land.FrictionHandOff`.
- `envkit.TestSeamMarkers_ReflectiveTestsAreMarked`: added `//lym:seam internal/battenshed#FrictionHandOff` to the NilSeams-reaching tests it named
  (battencli `wire_seams_test.go`, loomcli `wiring_seams_test.go`, `wiring_beam_test.go`, `wiring_darn_test.go`, envkit `envkit_test.go`),
  and listed the three new `Land.FrictionHandOff` seams as batten-only in loomcli's `intentionallyNil`.

## Left

None.
