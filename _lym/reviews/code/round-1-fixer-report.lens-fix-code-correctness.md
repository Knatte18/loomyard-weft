```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code the fix changed (fix-code-correctness).

**LOW**: `lymnet/farmserve/diskroot.go`, the end of `clean` (`if !granted.IsZero() || !oldest().IsZero()`). A run that is granted and ends entirely inside one clean-up makes both reads zero, so the order is recorded as carried out although items were kept for that run.
- Case: order `off`, and `clean` starts with no run, so `granted` is zero. A run is then granted. `removeUnused` lowers `keepSince` to its grant less `buildCacheMarkInterval` and keeps what was used since then. The run ends before the last removal returns, so `oldest()` reads zero again.
- Result: `r.carried = orders` is set and the moved hubs are dropped from `r.left`. `cleanDue` then sees nothing open, so the kept items stay until the ordinary 23-hour age takes them. That misses "goes once that run has ended" for `empty`, `off` and a hub moved to RAM.
- It needs a whole run to fit inside one clean-up, so it is narrow. No test covers it: the `during` row in `diskroot_test.go` leaves its run holding slots.

Nothing else is wrong as far as I traced it:
- **Lock order:** `scheduler.go` calls `pressure` and `trim` outside `s.mu`, so reading the oldest grant under `uses` cannot deadlock.
- **Disk-off requeue:** releasing and then queueing again holds no lock and cannot loop, since a request for RAM never mismatches `storageFor`.
- **Callers and tests:** every caller of the changed signatures matches. The parent's red-check output shows the new and changed test rows failing with their code broken.

Tool calls, two of the six allowed:
1. `grep` of `scheduler.go` for locking and trim calls, because my context did not hold the file.
2. `Read` of `scheduler.go` lines 140–434, to check the lock order and what `release` and `request` do; my context did not hold it either.

I created no throwaway repository.
