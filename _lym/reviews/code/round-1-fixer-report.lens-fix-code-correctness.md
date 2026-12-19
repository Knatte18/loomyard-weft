```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code this fix changed. I found no wrong result, broken caller or vacuous test; there is one LOW.

**LOW**: `cmd/lym/main.go`, `boundWaitingHeap` and `waitingGCPercent` ("boundWaitingHeap lowers the collector's heap growth target").
- `debug.SetGCPercent(50)` runs unconditionally, so it overrides an explicit `GOGC`.
- With `GOGC=20`, a marked process gets a higher target than asked, not a lower one. With `GOGC=off`, the collector is turned back on.
- The doc comment's "lowers" does not hold in those two cases.
- Skipping the call when `GOGC` is set, or saying in the comment that it overrides `GOGC`, would close it.

**What I ran through and found sound**
- **Stale-timer guard:** a lookup read that held the lock has reset the timer, so it fires again. A ref read leaves `lastArmed` alone, so the release goes ahead. On a real clock the timer cannot fire before `lastArmed` plus the idle period.
- **Conditional arm:** a failed lookup, a retried read and a read that hits `syncErr` behave correctly. Object access goes through the overridden `checkoutStorage` methods.
- **The added ref-read assertion:** it was red-checked and fails when the release is armed on every read.
- **Annotations:** the creel loop that adds the skip-seed key keeps the `hook-wait` annotation. `run` and `step` get theirs through `shedverbs`. No shortcut targets a marked verb.

Outside my lens: `reed watchdog`, `creel daemon`, `beam chase-wait` and `webster await-batch` look like waiting commands too and are not marked. I did not read them.

Tool calls:
1. Listed `internal/shortcutcli` and read `shortcuts.yaml`, to see whether shortcuts bypass the annotations; my context did not show them.
2. Grepped for waiter and keeper commands, to find separately spawned waiting processes; my context only showed the commands the finding named.

I created no throwaway repositories.
