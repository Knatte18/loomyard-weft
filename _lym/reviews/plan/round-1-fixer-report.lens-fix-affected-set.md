```yaml
lens: fix-affected-set
outcome: reported
```

The six findings whose premise is a set (F2, F5, F7, F9, F17, F21) each had their search rerun, and the fix covers every member of each. Findings I left unchecked: F3 (every `proc.StartTied` process group a runner's commands create), F13 (every caller of `startFarmListener` besides pair), F20 (every line a local attempt prints that a farm attempt might skip).

no findings

Evidence per set:
- **F5:** no `pattern/*.md` names `StartFarm` or the way tests start `lymfarm` besides `PATTERN-test-isolation.md:196`. Card 6 edits that bullet and the overview's Shared Decisions line follows it.
- **F7:** the stale passages in `internal/gatecli/doc.go` are lines 326-329, 347-348, 372, 385-386 and 752-753. Cards 8, 10, 12 and 13 now hold the file under Edit and rewrite those passages.
- **F17:** the only farm "spawns nothing" text about the dial loop is at `internal/farmserve/dial.go:33` and `PATTERN-daemon-wakeups.md:126-129`. Card 7 now rewrites both. The other matches (the heartbeat, the accept loop, the `tier0` rules) still hold.
- **F21:** the only production readers of run records are `chooseCap`, `longWait`, `ranEveryListedTier` and `callSpan` in `detachfront.go`, and `runReport` in `report.go`. Card 10 now covers all of them except `callSpan`, which needs no change once a no-verdict call is skipped.
- **F9:** the cap fields of `gaterun.Command` are `MemoryLimit`, `MemoryMB` and `SessionCapKey` (`command.go:28-33`). Cards 1, 4 and 11 now carry all three.
- **F2:** no `Getenv` call in non-test `internal/gaterun` files reads an env entry beyond those card 6 replaces.

Tool calls:
- Grepped `pattern/*.md` for `StartFarm` and `lymfarm`, to rerun F5's set of rule sites; my context held only line 196.
- Grepped `internal/gatecli/doc.go` for the falsified passages, to rerun F7's set; my context held only excerpts.
- Grepped farm code and patterns for "spawns nothing", to rerun F17's set.
- Grepped `.WallSec` and `.Outcome` across `internal` for F21; the results were unrelated, so the search was repeated.
- Grepped `internal/gaterun` for the cap fields and `Getenv`, for F9 and F2; my context lacked the Command struct.
- Grepped `ReadRunRecords` and `[]gateslot.RunRecord` across `internal` and `cmd`, to rerun F21's set of record readers.
