```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fix carried out as proposed.

**BLOCKING: the F7 change makes `replace-listener` wait on an active run.** Changed text: `replaceFarmListener` in `internal/gatecli/farm.go`, where `lockFarmListenerStart(location)` is now taken before the facts are read and `ReplaceListener` decides.

- `startFarmListenerUnderStartLock` calls `awaitListenerDrain` while holding that lock, when the listener no longer matches the address, token or forward and records an active run (`internal/gatecli/pair.go:570`). A gate call's background start and `pair` reach it through `startFarmListener`.
- While one of them waits, `lym gate farm replace-listener` now blocks in `AcquireWriteLock` for as long as the active run lasts. The deploy's `startListeners` hangs with it.
- Before the fix, this call read `ActiveRuns > 0` without the lock and returned `leave` at once.
- The verb's help still says "It never waits on an active run." (`internal/gatecli/farm.go:76`).
- The review's `## Rejected` bullet ruled this wait out only because "`ReplaceListener` then decides to leave before touching the lock". The F7 proposal as carried out removes that order.
- No test covers it: `TestFarmListenerLifeCycle` passed, and its `leave` case has no second caller holding the lock.

A change that keeps both properties: read the facts and decide once without the lock, and return `ReplaceNothing` or `ReplaceLeave` from there. Take the lock only for a start or end-and-start, then read the facts and decide again under it. A caller can still begin a drain wait between the unlocked read and the lock, so a non-blocking lock attempt that answers `leave` would close that too.

I found no breaking case in the other proposals carried out as proposed.

Tool calls:
1. `grep` for `lym-release-fetch`, `awaitListenerDrain` and the no-wait sentence across `internal`, `docs` and `tools`: my context did not show whether other tests assert spool removal, or where else the no-wait promise stands.
2. `ls -A` of the plugin cache version directories: my context showed only `.in_use` listings, not whether other Claude Code entries stand beside them for F1.
