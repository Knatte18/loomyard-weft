```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or changes, find the test row that would fail if it broke.

**Per behaviour, the test that pins it**
- **Arbiter renders before the attempt record (D2).** Pinned by `TestCall_RenderFailureSpendsNoSpawn` (`internal/shedarbiter/call_test.go`). On the base, `attempt.json` is written first, so the stat of the attempt directory fails the test. The second call then finds attempt 1 and hands on instead of spawning.
- **Tackler renders before the attempt record (D2).** Pinned by `TestTacklerCall_RenderFailureSpendsNoSpawn` (`internal/sheddriver/tackler_test.go`). It fails on the base for the same reason, and it also checks the second call's fresh spawn with a budget of one.
- **Amendment target still reaches the prompt.** Pinned by the `TestCall_SpawnPath` row "the amendment target is named in the prompt". The base row pinned that the target was read after the attempt record existed. D2 reverses that order on purpose, so dropping it removes a behaviour rather than loosening a check of one that still holds. The commit carries no `Loosened-Check:` trailer, which I leave to the handler; I raise no finding.
- **Arbiter newer-copy refusal at an awaiting review escalation hands over as stale-build with 0 halts.** Pinned by the `TestGoDriver_Settle` row "an arbiter refusing a newer build's board copy…". Without the retrack, the class and halt count would read review-escalation and 1, so `wantHaltClass`/`wantHaltsAtRow` fail. Without the hand-over, `wantCalls` fails.
- **Tackler newer-copy refusal hands over.** Pinned by the row "a tackler refusing a newer build's board copy…".
- **A hand-over already recorded under the on-disk build hands back.** Pinned by the row "…already handed over under the on-disk build hands back". The seeded `Build` "newbuild1234" equals the `Label()` of "newbuild1234567", so removing the `handedOver` check would hand over and fail `wantCalls`.
- **Unwired `HandOver` hands back.** Pinned by the row "no hand-over seam: …". Removing the nil check would panic.
- **On-disk build is the running build: hands back.** Pinned by the row "…when the on-disk build is the running build".
- **On-disk build unreadable on the new path: hands back.** Pinned by the row "…when the on-disk build cannot be read".
- **Other judge errors still hand back.** Pinned by the existing rows with plain `arbiterErr`/`tacklerErr` (`drive_test.go:442,450,456,510`).
- **Settle records unreadable on the new path: hands back.** No test.
- **Pause held inside `handOverOnNewerBoardCopy` before the hand-over.** No test. Rows 691/698 cover the pause before the judge call; row 727 covers `handOver`, not the new path.
- **`handOverTo` restores `untracked` when `AppendSettleRecord` fails.** No test. That covers both the escalation class on the new path and the `classOf` class on the build-changed path, and `drive_test.go` has no settle-append-failure field.
- **`handOver` refactor (untracked computed before `OnDiskBuild`, hand-over moved into `handOverTo`).** The build-changed rows (e.g. `drive_test.go:727`) pin the successful hand-over. `OnDiskBuild`'s error branch in `handOver` has no row. The new `onDiskErr` field is used only on the tackler path.

**Findings**

1. **MEDIUM**, design. `internal/sheddriver/drive.go:586-591,607-609`: a failed `AppendSettleRecord` should restore the stop's class (review or budget escalation when the record holds the stop open, else `classOf`) and count it as a halt. No row covers this new behaviour. Evidence: `drive.go:588-590` sets `untracked` from `d.stops.Stop.Class`, and `drive.go:608` restores it. The `drive_test.go` table has no way to make the settle append fail (grep found only `SettlePath: settlePath` at line 999).
2. **LOW**, design. `internal/sheddriver/drive.go:573-577`: no row covers the hand-back when the settle records can't be read on the newer-copy path, though `_lym/landing/summary.md:21` lists it as one of the bounds. Evidence: none of the new rows in `drive_test.go:730-777` makes `ReadSettleRecords` fail.
3. **LOW**, design. `internal/sheddriver/drive.go:582-584`: no row covers the pause hold in `handOverOnNewerBoardCopy`. A pause that starts while the judge call runs is held only here, and nothing checks it. Evidence: the only pause rows are `drive_test.go:691,698,727,797`, and none sets `arbiterErr`/`tacklerErr: newerCopy`.

Tool calls:
- grep of `drive_test.go` for settle-append-failure and pause rows. My context had only the diff hunks of that file, not its full row table.
