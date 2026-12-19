```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the fixer's plan edits.

1. **MEDIUM. Card 3 and `00-overview.md`, `Decision: the file-length ratchet`: the ratchet edit card 3 declares now has nothing to change.**
   - Card 3 now says the wake block "takes no more lines than today" and lowers the entry "only when the file shrank".
   - In `internal/sheddriver/drive.go` the change is line for line: the `else if` condition becomes an `else if` calling `wakeRestarts`. The expected outcome is that `drive.go` stays at 1035.
   - Card 3 still lists `cmd/lym#fileLengthRatchet` under **Edit**, so it names a target the implementer is not expected to touch.
   - The overview decision still reads "card 3 for `internal/sheddriver/drive.go`" as a file that card shrinks, and its "Applies to" still lists card 3.
   - Cards 33 and 35 keep the same conditional target, but their moved doc comments make a shrink likely.
   - I found no code showing whether an untouched Edit target is refused.

2. **LOW. Card 28, `TestDecideRedFirstRun` rows: the lead sentence no longer matches the row list.**
   - The sentence before the list still says the two tables "hold the cases of `TestRedFirstGate_VerdictPerLabelRecordAndExitCode` that need no git".
   - The new list has no row for "a check that exits any other code fails terminally" (`exit 9`, in `internal/loomshed/redfirstgate_test.go`), nor for exit 1 after a tier timeout.
   - The old wording ("the others failing") covered the failing codes generically. The exit 3 row reaches the same branch, so only the claim is stale.

3. **LOW. `00-overview.md`, Card Index line 21: it still says "the driver-beat case".** Card 21 now describes two second-waiter rows that are "the driver-beat rows", and card 23 was updated to the plural.

Tool calls:
- One `grep` over `internal/websterengine`, `internal/cardverify` and `internal/planparser` for a rule on untouched Edit targets. My context held no card-verify code.
