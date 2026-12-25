# Decide on run slots, a test race and gatecli time from the gate report

`farm-pair-watch-limit-decisions` · Note · feature

Depends on: [`farm-pair-watch-limit`](design-farm-pair-watch-limit.md)

The report `docs/research/farm-new-cpu-gate-times.md` has three findings that ask for a decision.

1. **Keep two run slots on Septim?**
   With the file-watch limit at 512, the watch failures are gone in three pairs at 32 threads.
   A pair takes 78 s, 28 % less than one gate after the other.
   One of the six gates still failed, on a test race that has nothing to do with file watches.
   The report speaks for keeping two slots, and says nothing about a third.
2. **Fix the race in `TestUntilStop_EnvelopeCurrency`?**
   The test in `internal/shedverbs` looks for the pid file before the loop has removed it, as read from the code.
   It failed in one of 28 calls.
   The proposed fix is to let the test wait until the loop has ended.
3. **Which change to `internal/gatecli` to make?**
   The package bounds a lone gate at 38 s. The savings are worked out, not measured, and do not add up:
   - fill the farms' shared toolchain directory in advance: 7 to 9 s, recommended first;
   - raise the limit on heavy process trees from 12 to 16 units: up to 7 s, after its peak memory is measured;
   - let a test set the farm's policy reread below one second: up to 7 s, with a change in `lymnet`.
