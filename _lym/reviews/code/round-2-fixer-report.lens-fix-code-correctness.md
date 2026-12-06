```yaml
lens: fix-code-correctness
outcome: reported
```

Lens fix-code-correctness: I found no defect in the changed code, but one twin of the writer-seat bug was left alone.

**Findings**

1. **MEDIUM — twin left unfixed:** `internal/shedadapters/burlerfix.go:343-345`, `internal/shedadapters/burlerreview.go:487-489` and `:493-495`.
   - Where: the `NotStarted` branches after two consecutive died/timeout outcomes.
   - What: they rebuild the start failure as plain `shuttleengine.ErrNotStarted`, the same pattern the fix replaced in `writerExit`. `shedtransient.Class` returns `TransientAgentStart` for plain `ErrNotStarted`, so the driver relaunches a burler half whose start ended on the setup screen.
   - Not verified: whether the half result type (`result.Fix` / `result.Review`, `describeHalf`) carries a setup-screen marker. I saw only the `result.NotStarted` check. If it has none, the cause is lost one layer lower and this needs a design call.

**Checked, no finding**

- **`gatefixer.markTransient`:** a start error joining `ErrNotStarted` and `ErrSetupScreen` returns unmarked, so `TransientOf` is empty. A plain error is still marked `agent-start`.
  - `abandon` also goes through this guard. Its cause could in principle hold `ErrSetupScreen`, but that cause is a resolve, register or save failure, so the guard never fires there.
  - The new row `SetupScreenStartIsNoTransient` fails with the guard removed (`transient class = "agent-start"; want ""`), as run in the red-check.
- **`shedtransient.Class`:** the setup-screen check now runs first.
  - An error joining `ErrNotStarted`, `ErrSetupScreen` and `ErrFixerFork` returns empty; without the top check it returns `TransientFixerFork`, so the new row fails with the defect in place.
  - The older row "not started on the setup screen is no transient" still holds.
  - `Mark` with class "" returns the error unchanged. A pre-marked setup-screen error therefore keeps its mark, and that case is now handled at the marker, which is why the two pre-marked rows were dropped.
- **`seatengine`:** `SetupScreen` is set only on the failed non-assistant `seatRun`, from `errors.Is(err, ErrSetupScreen)`. `startSeat` wraps with `%w` and `ModelKey.Wrap` returns the error unchanged when it is not a requirements error, so the cause survives.
  - `SeatResult{` has one construction site, `engine.go:231`, and it is keyed. The grep found no unkeyed literal that the new field could break.
  - The assistant `notStarted` path leaves the field false. An assistant never ends the step, so that is harmless.
- **`writerExit`:** `Result{SetupScreen: x}.NotStartedCause()` returns `ErrNotStarted` when false and the joined error when true. The new row fails when `ErrSetupScreen` is absent from the chain.

**Tool calls**
- `grep` for `StartError`, unkeyed `SeatResult{` and `ErrNotStarted` across `internal` Go files: checked that no other construction site or non-test consumer of `SeatResult` or `StartError` was affected, and found the twins above.
- `sed -n` on `burlerfix.go` 330-350 and `burlerreview.go` 478-498: read the twin sites, which my context lacked.

I created no throwaway repositories.
