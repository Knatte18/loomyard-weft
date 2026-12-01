```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun the set searches behind the findings and check the fix covers every member. No findings.

- **F3 (ticket-creation race):** `queueTicket` has two call sites, `pool.go:183` and `pool.go:223`. Both go through the changed function, so both get `lockNewTicket`'s retry.
- **F3, other probed locks:** the slot lock at `pool.go:383` and the drain lock at `pool.go:304` are shared names, so a busy answer means someone holds them and is handled as such. The race is specific to a ticket name unique to its creator, and `queueTicket` is the only creator of those.
- **F4 (door call):** `_lym/landing/summary.md:90` now says one-way, and nothing else in that file says two-way.
- **F1, F5, F6, F7, F8:** these premises name single tests or single rows, not sets, so there was nothing more to rerun.
- **F2:** it asked for one test, and `TestFarmWaitMovesToThisMachineWhenItsSlotFrees` is that test. The fixer dropped the farm-down variant because a dying farm ends the in-flight request first, and its summary text says so. I did not re-check that claim.

Tool calls:
1. One `grep` for `TryAcquireWriteLock`, `queueTicket(`, `heldTickets()` and `lockNewTicket` across `internal`, plus `two-way`/`one-way` in `summary.md`. I needed the callers of the changed function and other creators of probed lock files, and my context held neither.
