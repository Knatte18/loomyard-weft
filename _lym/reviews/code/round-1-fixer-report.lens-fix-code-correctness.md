```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code this fix round changed.

LOW: `internal/gatecli/farmchoice.go`, `placeTier`, `if weighed && (current == nil || choice.Machine != current.machine || lacksSlot)`. A throttle that starts during a farm wait does not requeue the run while this machine's gate pool cannot be read.
- `weighMachines` returns `weighed=false` whenever the local pool read fails and `current != nil`, so `lacksSlot` is never acted on.
- Concrete case: the run waits on the farm, the pool's `Limits`, `Holders` or `Waiters` fails on each tick, then `throttle on` is run. The pre-throttle request stays queued with no slot lock.
- At the grant, `placeRun` reads the throttle as on, so the run uses `-p=2` and records `throttled_until`, but it can run beside this machine's slot holder. That breaks the "a throttle that starts while the run waits on the farm ends that wait and starts it again" sentence in the `placeTier` doc comment.
- The case is narrow, since it needs an unreadable local pool.

I found nothing else. I traced these paths:
- the re-pair drop (`updateFarmMachine` on the target and then on the other machines, including a failed render or write on another machine)
- the restart under a held or unheld slot lock, including a grant that races the cancel
- the throttle read at the grant
- unreadable throttle records
- the bar refresh
- the `throttled_until` trace and the click's `cd`

The new and changed assertions for F1, F2, F6 and F8 were seen failing with their code broken.

Tool calls: none. Throwaway repositories: none created.
