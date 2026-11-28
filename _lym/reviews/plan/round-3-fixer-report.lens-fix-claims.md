```yaml
lens: fix-claims
outcome: reported
```

Lens: fix-claims. I checked each sentence the fix added or rewrote in cards 2 and 3 against the code at HEAD.

**MEDIUM: the card says this call holds the lock, but in production a detached child holds it**
- **Changed text:** card 3, `_lym/plan/03-remove-rule.md`, in the paragraph that replaced old line 113: "so all of them run while this call holds the teardown lock, before the hand-off, as today."
- **Summary:** outside a test binary, `remove` never takes the teardown lock in its own process. A detached child takes it and holds it on the call's behalf.
- **Evidence:**
  - At `internal/fabricengine/remoteteardown.go:327`, `holdTeardown` takes the lock in process only when `!handOff || testing.Testing()`.
  - Otherwise `spawnTeardownHold` gives the lock to a detached child at `remoteteardown.go:338`. `childHold` is "a teardown lock a detached child holds for this process" (`:367`).
  - Outside local mode, `remove` passes `handOff = !localMode` (`remove.go:193`).
  - The review's own wording covers both cases: "while the command still holds, or has had its child hold, the teardown lock".
- **Fix:** write "while the teardown lock is held, by this call or by the child it started".

All the other claims hold:
- **Hook order and exits.** `removeAfterTeardownHook`, then the refill check gated on `pair.taskWorktree`, then `deleteWarpBranch` is the order at `remove.go:291-307`. `removeSibling` returns an error only when the sibling worktree is still on disk (`remove.go:450-456`), so the exits match today's.
- **Steps before the hand-off.** The clears, `dropHeldRecordsRef`, `housekeepHook`, then `housekeepStores`, all run before `hold.finish` (`remove.go:312-327`, `:356`).
- **Local mode.** It runs no housekeeping (`remove.go:322`). It reaches the clears only when no earlier step returned an error.
- **Test hook order.** In a test binary the hold is in process. `finish` runs `runRemoteTeardown` (`remoteteardown.go:364`), where card 2 places the read hook, so the housekeeping hook fires first.
- **Card 2, no records origin or no records tip.** Today the task-branch delete still runs. An empty tip returns no skip reason (`archive.go:115-116`). The no-origin case gives the skip reason, and `deleteTaskBranchOnOrigin` runs whatever `archiveSkipped` and `leaseTip` hold (`remoteteardown.go:130-145`).

Tool calls:
1. grep of `holdTeardown`, `inProcessHold.finish` and `childHold.finish` in `remoteteardown.go`: my context did not show who holds the lock in production.
