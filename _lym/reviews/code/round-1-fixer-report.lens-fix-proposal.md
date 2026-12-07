```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fix carried out (fix-proposal lens).

**1. MEDIUM: `release.go` `release`, the filter `dep.Ahead && dropped[dep.Slug]` (F4 proposal)**
A unit dropped because its task started or was released between the plan's reading and the write loses the edge from later units, though that task now runs or stands released.

- Case: drafts A and B share a module label, and the plan releases A ahead of B.
- A starts a run before its release. `release(A)` returns false and A enters `dropped`.
- `release(B)` removes the A edge, so B is released with no wait on a running task on the same package.
- The review's F4 fix says "A slug that is running or already released stays", but `Ahead` records only the planning-time state. `release` already holds the fresh `bySlug`, and it never checks `bySlug[dep.Slug]`'s status.
- The `raced` row in `release_test.go` has label `bug` and no later task shares a module label with it, so no test catches this.

**2. MEDIUM: `held.go` `payHeld`/`retryHeld` (F1 proposal)**
A retried hold can put back a pause the operator or orch has already lifted.

- `tenderengine.Pause` writes the live pause entry first (`pause.go`, `pauserecord.Update`). It can still return an error afterwards, from `req.Added`, `req.Record`, `coveredSessions` or the grace loop.
- `HoldOwed` then stays true although the run is paused. After `lym tender resume`, the next tick calls `Hold` again and adds a new entry.
- For an escalated halt, the only guard is `HeldRound`, which reads the run's awaiting status and escalation facts. A resume changes neither, so the run is held again.
- A `settle: operator` halt has `Escalated` false and no guard at all. A retry can hold a run that has already moved past that halt.
- A persistent `req.Record` failure re-holds the run on every tick.

**3. LOW: `dobbyautonomy.go` `heldRoundReading` (F11 proposal)**
Not every `EscalationFacts` error is transient, so a round over a corrupt record is now never held by lym.

- `shedadapters/escalationfacts.go:79-81` returns `found=true` with an error for a circling decision file that does not read.
- That file stays corrupt. `holdHeldRound` returns false without recording the halt, and `retryHeld` has nothing to retry. The "later notice of the same halt" that F11 relies on may never come.
- `role-autonomy.md` lists the held rounds the orch holds itself as an accept the verb refuses and a Finalize halt. A round over an unread input that lym failed to hold is in neither, though the paragraph's lead sentence, "only for a held round lym did not hold", still covers it loosely.

No case found against the F2, F3, F5, F9, F10, F13, F14 or F17 proposals.

Tool calls:
1. `grep` for `EscalationFacts` and `ReadEscalationFacts` in `arbiterstop` and `shedadapters`: my context did not show which errors the reader returns.

No throwaway repository created.
