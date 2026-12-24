```yaml
lens: fix-proposal
outcome: reported
```

Task: I challenged the reviewer's proposals that were fixed as proposed (F1, F3 to F8). I found two cases, both on F6 and both LOW. F1, F3, F4, F5, F7 and F8 held.

1. **LOW**: F6, `moveUnheldFarmMachineDir` and `holdThrottleSlot`. The proposal narrows the reported failure but does not close it.
   - A run waiting for the slot retries only once each interval. Run A holds the slot and run B waits.
   - A releases, and before B's next try a third gate call takes the free lock in the old directory, renames it and releases.
   - B's next `lock.TryAcquireWriteLock` opens a path under the missing directory, so `holdThrottleSlot` returns the same error as before (`farmthrottle.go:271-276`).
   - The window is at most one interval. Either name it as residual in the report, or have `holdThrottleSlot` handle a vanished directory.

2. **LOW**: F6, the `continue` in `recordFarmMachines` when `adoptFarmMachineDir` reports the move waits. A hub pairing for the first time can run unthrottled.
   - The case: a throttle is on, another run holds the slot in the not-yet-moved old directory, and a hub the old record does not list makes its first gate call.
   - That hub is now recorded nowhere. `hubThrottle` keeps only records that list the hub (`hubFarmMachines`), so it finds no throttle and sends a second run to the throttled farm machine.
   - Before the fix, this call renamed the directory, recorded the hub and throttled it.
   - The review's own justification covers only "the hubs it lists".
   - It lasts until a later gate call of that hub finds the slot free.

Tool calls:
- Read `configengine.Unset` in `set.go`, to check that the unset F4 names removes only the listed keys and not the kept ones (it does); my context lacked its body.
- Searched `lymnet` for where peer destination, own-user and farm name are set; this was not in my context.
- Read `farmcore.ChoosePeer`, which clears an own-user peer's destination, so F7's sentence holds; my context lacked it.

I created no throwaway repository.
