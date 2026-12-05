```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change, find what calls, reads, asserts or describes it outside the touched lines.

**Per change, the set found, covered or not**

1. **`lockIsHeld` probes with a shared lock instead of an exclusive one** (`internal/gateslot/pool.go:484`)
   - Callers in the package: `Acquire`'s drain check (pool.go:172), `Holders` (pool.go:434), `Draining` (pool.go:466) and `Inherited` (pool.go:478). The probe still reads every holder as held, because every holder takes an exclusive lock: `tryAcquireSlot` (pool.go:406), `acquireDrain` (pool.go:327) and `lockNewTicket` (priority.go:139). Covered.
   - Callers outside the package:
     - `Holders` from `fabriccli/anchordeps.go:236`, `beamcli/dobbydeps.go:113`, `dobbyengine/gatehold.go:81`, `dobbyengine/runstall.go:94` and `gatecli/detachfront.go:906`;
     - `Inherited` from `gatecli/detachfront.go:306` and `driftengine/steprun.go:293`.
     A holder holds its lock exclusively, so these get the same result as before. Nothing outside gateslot takes a shared lock on a slot, drain or ticket file, so no shared holder can read as free. Covered.
   - Tests that use the probe or a holder's lock: `priority_test.go:63` (`heldTicketCounts`), `pool_test.go:415, 512, 583`, `pool_test.go:310` and `gatecli/test_integration_test.go:1660`, which take the drain lock exclusively. Each assertion still holds. Covered.
   - Docs: the `lockIsHeld` doc comment (pool.go:482–483) and the package doc (`doc.go:32–33`) were updated in the diff. The `lockNewTicket` comment (priority.go:135–136) says a probe can hold a new ticket's lock for an instant, which is still true of a shared probe. `lock.ProbeGrace` (lock.go:19–22) is unaffected. Covered.

2. **`heldTickets` stats each ticket, takes a shared lock and removes a file it recreated** (`priority.go:209–232`)
   - Callers: `outranked` (priority.go:172) and `Waiters` (priority.go:244). External callers of `Waiters`: none outside gateslot. Covered.
   - Docs:
     - the `heldTickets` comment (priority.go:184–189) was updated;
     - `Waiters` (priority.go:241) still says only that a ticket older than a minute is removed;
     - `doc.go:37–38` still says a crashed waiter's file of any rank is removed once it is a minute old.
     Both stay true, since a recreated file is not a crashed waiter's ticket. Covered.
   - Error behaviour: a failed stat other than not-exist is now returned. It reaches `Acquire`, `AcquireSlots` and `Waiters` through their existing error returns. No caller asserts the old swallowing of that error. Covered.

3. **`TestWaiters_DescribeEveryWaiterWhoseTicketIsHeld` holds a shared lock on the crashed waiter's ticket** (`priority_test.go:139–144`)
   - The final assertion that the queue files are still `2-1-1.lock` and `2-1-1.yaml` (priority_test.go:196) still holds. The ticket is fresh, and the stat after the lock shows the same file, so it is not removed. Covered.

4. **`TestAcquireWithin` counts the given-up call after it returns** (`kwinplace/runner_test.go:595–625`)
   - The production `acquireWithin` (runner.go:429) is unchanged. The later `counted` and `calls.Store(0)` steps (runner_test.go:617, 628–633) are unaffected. Covered.

**Rules, PATTERN and commit messages**
- `PATTERN-gate-slot` and its background file set no rule on the probe's lock mode, and no PATTERN entry names `lockIsHeld` or the queue tickets. The directive declares no PATTERN changes, so nothing has to land.
- No `Pattern-Departure:` trailer is present.
- 0ac8a37fc carries a `Root-Cause:` trailer naming the exclusive try-lock and the recreating lock call, both of which the diff changes.
- 01d229960 carries `Root-Cause:` and `Loosened-Check:` trailers. The loosened-check trailer gives a measured cause: the recorded gate logs show a count of 0.
- No stencil, spec or repository doc outside gateslot describes the probe's lock mode.

**Findings**

None. No member of the affected set is left wrong.

**Tool calls**
1. Read `internal/gateslot/doc.go` lines 1–60, grepped gateslot for the probe functions, and grepped `docs/`, `pattern/` and `PATTERN.md` for queue, drain and ticket text. My context held only the doc.go diff hunk, not the package doc around it.
2. Grepped `internal/` and `cmd/` outside gateslot for `Inherited`, `Holders`, `Draining` and `Waiters` callers, and for direct slot, queue and drain lock paths. My context had no callers from outside the package.

No throwaway repository was created.
