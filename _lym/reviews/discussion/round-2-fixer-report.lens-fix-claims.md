```yaml
lens: fix-claims
outcome: reported
```

fix-claims lens: I checked each claim the fix added or rewrote against the code at HEAD.

Claims that hold:
- The lock wait polls every 10 ms in a `select` on `time.After` and returns as soon as the lock frees. Evidence: `oslock.go:20`, `:57-69`, flock `tryCtx`.
- A rewrite that lands after the wait ends leads to a posted notice. Evidence: `loop.go:403-407`, `postRefusedReexec` at `loop.go:729-737` posts when the record still holds this process's pid.
- The holds and the rewrite sleep are `time.Sleep` calls. Evidence: `loop_test.go:742`, `:447`.
- A timer wait in a `select` goes uncounted. Evidence: `PATTERN-test-speed.md:367-368`.
- Only `:192` and `:481` wait `lock.ProbeGrace`: these are the fresh starts under a held lock (`loop.go:392`).

Findings:

1. MEDIUM — support-log.md Rejected alternatives, the rewritten D9 bullet: "their waits of up to three seconds hold each run".
   The code does not behave this way.
   The 3 s waits in the release subtests (`loop_test.go:465`, `:520`) end when the lock is released after `loopLockHoldTime`, 600 ms (`:722`, `:742-743`), because `AcquireWriteWithin` returns once the lock frees (`oslock.go:62`).
   Only the waits behind a lock that stays held run their full length: 400 ms at `:421` and `:537`, and 1 s at `:442`.
   This also contradicts the decision record's new D9 text, which says the wait "costs no more than the hold".

2. LOW — decision-record.md D9: "the bound the loop harness's context sets on `Run`".
   The harness's one-minute context (`loop_test.go:182`) does not bound the lock wait.
   `lock.AcquireWriteLockWithin` takes no context (`lock.go:41`), and `oslock.AcquireWriteWithin` builds its timeout from `context.Background()` (`oslock.go:58`).
   The two values are equal, but the context does not enforce the wait's bound.

3. LOW — decision-record.md D9: "Only the rewrite step waits its `ReexecLockWait` out, since its lock stays held".
   The sentence holds among the three kept steps only.
   The flow's re-exec refusal step also waits its `ReexecLockWait` out, under a lock held by `holdLoopLock` (today `loop_test.go:418-437`, `:534-547`, each with 400 ms).
   Read across the whole flow, "Only" is false.
   The criterion's wording, "a lock wait above 500 ms that its step waits out", already covers those steps.

Tool calls:
- Read `loop.go:340-460` to check the lock-wait and notice path behind the new D9 claims, which my context lacked.
- Read `lock.go:36-60` to check whether `AcquireWriteLockWithin` adds anything over oslock or takes a context, which my context lacked.
- Grepped for `postRefusedReexec` to check the claim that a late rewrite posts the notice, which my context lacked.

I created no throwaway repositories.
