# Gate fixer reply

## Fixed, both in one `fix:` commit

- `internal/reedengine.TestSelvageIdentifiersConfinedToSelvagePane`:
  moved `viewerOnUntouchedShellLocked` from `ownwindow.go` to `selvagepane.go`, unchanged.
- `cmd/lym.TestCLIForm_EveryCommand`:
  removed the `--skill` paragraph from the Long text of `shuttle run`, to bring it under the cap.
  The plugin note and the load order now stand in the file comment of `internal/shuttlecli/run.go`;
  the `--skill` flag help already states the order.

## Left: not in the report, and not caused by the fix

`lym gate test --gate darn-write` reports no failing test, but still exits 1 on two budget findings:

- `internal/dobbyengine` declares 594 tests, past 593 at the merge base.
- `internal/reedengine` declares 440 tests, past 439 at the merge base.

The fix adds no test.
Clearing them means folding tests or `lym gate baseline raise <package> --reason <why>`.

## Not run

The gate names `TestWindowsAndLayout_RealTmux` (tier2, `internal/reedengine`) as edited by the branch and not run by it;
I did not run it.
