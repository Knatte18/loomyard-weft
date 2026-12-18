```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fix carried out (F1 option b, F9, F14).

**1. BLOCKING: the gate installed in `internal/beamcli/cli.go` `runDobbyWith` (F1) can deadlock a restarted prime dobby under a hibernate's hub pause.**
- A fresh start owes a catch-up: `dobbyengine/loop.go` `recordStart` calls `d.oweCatchUp()`.
- `tick` runs `d.catchUp` synchronously (`catchupwait.go:62-76`). This happens well before `d.deps.Tick`, where the prime calls `carrier.Tick()` (`beamcli/dobbyprime.go` `primeTick`). `catchUp` checks no pause.
- The catch-up pulls Bolt and fetches runs (`battencli/catchup.go:247-305`). With the new gate, those calls wait in `pauserecord.Network` on `context.Background()` for as long as a hub entry stands.
- `Carrier.Tick` is what takes up the pending request and lifts a dead carrier's entry (`hibernateengine/carrier.go:42-55`).
- So if the dobby restarts while a hibernate's hub entry stands (reboot instead of resume, crash, stop and start), the loop blocks before the carrier and the request never lifts its own pause. Before the fix, the dobby had no gate and got through.
- A sleep without a restart is safe, because the carrier's sequence runs on its own goroutine.

**2. MEDIUM: under F1 option (b), a `batten cancel` can no longer end a pass held at the gate.**
- The gate wait ignores the pass's context (`pauserecord/hold.go:456`), and no end signals the dobby.
- A pass held by a hub pause therefore keeps the driver and run locks. The cancel is built to run under a pause (`ExemptGate`, `battencli/cancelcmd.go:223`), but its lock wait runs out and reports busy until someone resumes the hub.
- A pass in its own process was ended by the cancel.
- `_lym/landing/summary.md` Open risks says rerunning the cancel finishes it, and does not name this case.

**3. MEDIUM: the `runBootstrapChild` doc comment (F14, `internal/battencli/bootstrapchild.go`) gives a false reason.**
- It says "a cancel that ended ctx has already ended the run's processes".
- `stopOnCancel` and `driverStep` end the context as soon as the cancel lock is held, which the cancel takes before it ends any process.
- The converse gap also exists: the watch may take up to 30 s to notice a cancel. A child started after the cancel's `End` but before then passes the `ctx.Err()` check, and nothing signals it. The old `CommandContext` would have killed it once the watch fired.

**4. LOW: `proc.Detach` on the bootstrap child (F14) changes a hand-run `lym batten run`.**
- The child is now in its own session, so Ctrl-C or a terminal hangup no longer reaches it.
- It keeps bootstrapping after the batten process has died, and its registered record is the only way left to end it.

F9's test (`leftover_test.go`, "a pass in flight holds the binary check"): no finding.

Tool calls (3 of 6 budgeted purposes, 4 calls in all):
- grep of the gate's exempt and covered users, with `remoteteardown.go` and `hibernatecli/deps.go`: these were not in context.
- grep of `catchupwait.go`, the hibernate watch and wake files and `dobbydeps.go`: the catch-up and carrier code was not in context.
- grep of the carrier wiring and `oweCatchUp` sites, then `recordStart`, `primeTick` and `catchup.go`: needed for the tick order.
- grep of `carrier.go`: to see whether `Carrier.Tick` is synchronous.

I created no throwaway repositories.
