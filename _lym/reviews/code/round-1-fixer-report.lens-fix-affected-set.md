```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the F1 and F2 fixes.

**Findings left unchecked:** none.

**1. MEDIUM: the F2 text at `internal/gatecli/cli.go:69`**

"seams holds … the slot poll of every call" states behaviour the code does not hold. Only the `gate test` calls take `seams.slotPoll`.

Evidence:
- `cli.go:122` (`slotPoll: seams.slotPoll`) is the only place the seam reaches a `testRequest`, and `run.go:172` sets `exe.pool.Poll = request.slotPoll` from it.
- `redfirst.go`, in the `run: testRequest{…}` literal near line 118, sets no `slotPoll`.
- The card-verify line's runner is built in `cardverify.go:126-133` (`cardTarget.runner()`) with `Slots = hubgeom.GateSlots(...)` and no `Poll`, although `runCardVerify` receives `seams`.
- `RunGate` in `rungate.go` also sets none, but it takes no seams.

The wording came from the review's `fix` key, which copied the type comment at `detachfront.go:77` ("the slot poll of every call"). That sibling carries the same overstatement. A wording limited to `gate test` calls would hold at both sites.

**F1:** no finding. I searched the test lines the branch adds for expected values taken from `gateslot` helpers or wording constants. The `RunnerCrashLine` row was the only one that took a whole rendered line from a helper, and it is now a literal. The other hits (`FailedRunsPrefix` and `RoleClause` in `run_test.go`, and `FailedRunsPrefix` as a search anchor in `test_integration_test.go`) are exported constants, with any remaining wording written literally.

Tool calls:
1. Searched the branch's added test lines for `gateslot` helper-derived expected values; my context held only part of the test diff.
2. Searched the `gatecli` comments that describe `seams`; my context held only `cli.go` and the review's citations.
3. Searched for `seams`/`slotPoll` in `cardverify.go`, `detachrun.go` and `cli.go`, and read their diff; neither of the first two was in context.
4. Read `runCardVerify`, all `testRequest{`/`slotPoll` sites and the nearby `cli.go` fields; not in context.
5. Read `rungate.go`, `cardTarget.runner()`, the `detachSeams` type and the pool setup in `run.go`; not in context.
6. Read the `testRequest` literal in `redfirst.go` and searched `internal/cardverify` for `Poll`; not in context.

I created no throwaway repositories.
