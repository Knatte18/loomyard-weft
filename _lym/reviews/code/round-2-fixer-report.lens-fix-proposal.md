```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposal behind F1, the only finding fixed as proposed.

**LOW**: `docs/gate-farm.md`, the added line "and the machine choice does not see the runs that wait for that slot."
- **What is wrong:** the doc never introduces "the machine choice", so a reader of this page cannot tell what it is or whose choice is meant. The doc line also drops the "of other runs" that the code comment has.
- **Evidence:** a case-insensitive grep of `docs/gate-farm.md` for `choice`, `choos` and `weigh` matches "choice" outside line 420 only at line 199, about the dial method. It matches no `weigh`, and `choos` matches nothing.
- **Possible wording:** "and a run that chooses between this machine and the farm does not count the runs that wait for that slot."

I found no case where the added statements are false:
- `requestFarmLease` has one caller (`startWait`), and it waits for the slot before `leaser.Request`.
- `holdThrottleSlot` polls a try-lock, so priority plays no part in who gets the slot.
- `weighMachines` reads only the local pool and the farm's queue report, not the wait records.

Throwaway repositories created: none.

Tool calls:
- grep for other farm lease request callers, doc terms and wait record readers: my context did not show whether another path bypasses the slot.
- grep of `docs/gate-farm.md` headings and choice terms: my context held only the throttle section of that file.
