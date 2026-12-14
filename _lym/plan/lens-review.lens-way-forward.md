```yaml
lens: way-forward
outcome: reported
```

Lens: way-forward. For each refusal, stop or recovery step the cards add, I checked whether the next step it names can succeed from the state it leaves. I made no extra tool calls.

1. **MEDIUM** — Card 8, tenting switch (D1, D9): a hung tenting child has no end action, so nothing named can release it.
   - Card 8 adds the `tenting` row to card 7's action table. The row's child registers under `runproc.HubOwner`.
   - Card 9's switches offer the end action, "as an inbox item's does". Card 8 never gives the header's tenting switch an end action or a running state.
   - So a hung `config shuttle --layer default` child holds the re-exec and the idle exit with nothing on the page to end it. D1 says a hung D9 child holds them "until D9's end action".
   - Card 6's anchor note says to "end each with the end action on its item in the hub view". For this child no such item exists, so the move waits for ever.
   - Fix: the tenting switch shows the running child and offers the end action, as card 9's switches do.

2. **MEDIUM** — Card 7, the closing 409 (D1): its only way forward, a page refresh, cannot succeed while an action holds the restart.
   - The 409 names "the restart onto the new binary and that the action can be taken again once the page refreshes".
   - A closing server re-execs only once no action is in flight. While a D9 child hangs, a refresh still meets a closing server, and every new action still gets 409.
   - Card 7 builds `notes()` but only card 8's autonomy pid is said to reach the 409.
   - Fix: the closing 409 names each action in flight from `lifecycle.notes`, with the end action on its item, or the pid for the autonomy write.

3. **MEDIUM** — Card 6, the anchor wait note (D9): "use the end action in the hub view" fails when no server holds the child.
   - The child runs in its own session through `proc.Detach`, and its record lives on after its server ends: SIGTERM, a crash, or card 11's `awaitActionsAndEnd`.
   - A new server starts with no flights, since card 7 persists only ended outcomes. So no item offers the end action, and the move waits for ever.
   - The note already has each child's pid (`<verb> of <owner> (pid <pid>)`).
   - Fix: the note also names ending that pid as a way forward.

4. **MEDIUM** — Card 7 and card 11, stopping the server (D1, D15): the stop path ignores the lifecycle hold, so it orphans children and leaves a race.
   - Card 7 hooks the hold only into the replaced and idle checks. On `ctx.Done()` `watchServer` returns `exitStopped` (`internal/hubview/run.go:282`) without `lifecycle.check`, so a running child outlives its waiting goroutine. D1 says "no child outlives the goroutine that waits on it".
   - Card 11's `awaitActionsAndEnd` reads `State.Actions` and then sends SIGTERM. An action that starts between the read and the signal is orphaned.
   - D15 says the end waits "as D1's re-exec waits": marked closing under the lock first.
   - Fix: on the stop signal the server marks itself closing and exits once no action is in flight.
   - Fix, second part: or open's end goes through such a closing mark rather than a bare read of the state.

5. **MEDIUM** — Card 11, `awaitActionsAndEnd`: the wait can last for ever, and a stale action list holds it.
   - The card states no liveness check of the server during the wait. If the server dies while `State.Actions` is non-empty, the record keeps the stale list, open waits on it for ever, and its note names actions no server runs.
   - The wait has no cap. An orch session passes `refuseRunAgent` and can block on it, while PATTERN-daemon-wakeups says a wait an agent blocks on takes its cap from the keep-warm resolver. The existing open caps its opener this way (`internal/viewcli/open.go:106-108`).
   - Fix: stop waiting once `hubview.Live` reads false, and cap the wait by the keep-warm resolver for a named session.

6. **MEDIUM** — Card 11, `startingState` (D15): a fresh plain serve inherits the previous dev directory. Open then misjudges the mode, and plain-mode hand-offs are lost.
   - `startingState` copies `DevDir: previous.DevDir` unconditionally (`internal/hubview/run.go:192`). Card 11 edits `startingState` but never says a fresh serve's `DevDir` comes from its own `--dev` flag (empty without it).
   - As written, a plain server started after a dev one keeps `DevDir` set. `lym view open` without `--dev` then reads its `DevDir` as different from the one asked, ends it and starts it again on every open.
   - Card 11's `setHanded` would also mark every path handed to the plain server as `Dev`, so the next plain serve drops it.
   - Fix: the starting state takes `DevDir` from `Options.DevDir`, and only a re-exec (`KeepIdentity`) keeps the previous one.

7. **LOW** — Card 11, the dev-mode POST refusal: the 403 names dev mode but no way forward.
   - The operator's next step is `lym view open` without `--dev`, which ends the dev server once no action is in flight.
   - Fix: name it in the refusal.

8. **LOW** — Card 7, `checkAction`'s 422 refusals: none states a way forward.
   - The cases are:
     - an item no longer present;
     - a closed ask;
     - a task worktree not on this machine;
     - empty free text.
   - Fix: e.g. "the item is gone; refresh the page", "fill in <field>", and, for a pair not here, the owner machine or `lym fabric pairs`.

9. **LOW** — Card 10, the owned-elsewhere refusal: "<owner> owns this run; act on it there" omits the handover.
   - PATTERN-owner-machine hands a run owned elsewhere over by naming `lym adopt`.
   - Fix: the title and refusal also name `lym adopt <subject>` here.

10. **LOW** — Card 9, the farm panel: two of its states stop without a way forward.
    - A hub with no farm machine paired shows "one line saying so", with no next step. Fix: name `lym gate farm pair --ssh …` from the prime, as `pickFarmMachine`'s refusal does (`internal/gatecli/farmthrottle.go:116`).
    - A farm machine row whose throttle record does not read shows its cause, and the card does not say whether the row keeps its throttle switch. Fix: name `lym gate farm throttle off <machine>`, which rewrites the record, or keep the row's switch enabled for it, as `farmThrottles` does (`internal/gatecli/farmthrottle.go:497`).

Further tool calls: none.
