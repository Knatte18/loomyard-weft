```yaml
lens: fix-proposal
outcome: reported
```

My lens is fix-proposal: for each proposal the fixer carried out, I tried to build a case where it is wrong or breaks something elsewhere in the record.

Proposals challenged:
- F1, separate ports: one concrete case found.
- F2, marking dev-mode paths: one LOW case found.
- F3, moving `primeOfHub` into `internal/hubgeom`: no breakage found. `hubgeom` already imports `lymcwd` and `fabricengine`, so the move adds no import cycle.
- F5, the re-exec lock, the child bound and the anchor wait: three cases found.

**Findings**

1. **MEDIUM** — D15 Bound, "a server without dev mode never binds the port a dev-mode server last used, and takes a free one instead", together with D1's "never bind each other's port".
   - Summary: only the last dev port is excluded, so a server without dev mode can still bind an older dev port whose tab is still open.
   - Case: the operator runs a dev server on P1, switches back (served on P), then runs a dev server on P2, so the state file now records P2. Later the operator switches back again while P is taken by another process. The new server takes a free port, which may be P1. A script in the still-open P1 dev tab now posts with Origin `127.0.0.1:P1`, which is the server's own origin. D2 passes it, and the browser sends the new cookie.
   - The same happens on a first serve with no recorded port.
   - Evidence: the record keeps one dev port ("records the dev port apart"), and the fallback is "otherwise on a free one" (D1).
   - So "never share a port" holds only against the latest dev server.

2. **MEDIUM** — D1, "An action's start and the watch loop's re-exec and idle checks run under one lock … a check that finds an action in flight waits for its end", read with D9 letting a timed-out child "run on".
   - Summary: the text does not say whether the check holds the lock while it waits.
     - If it does, one hung child blocks every later action start.
     - If it does not, nothing enforces "no action starts once a check has seen the binary replaced".
   - Case: a `lym config` child hangs past `actionChildWaitBound`, and the binary is then replaced. Every later click on any hub either hangs with no answer or meets a refusal the record never defines. This lasts until something outside the view ends the child (D1's last line).
   - The record names no answer for an action that arrives while a re-exec is pending.

3. **MEDIUM** — D9, "The move therefore waits, as it waits for a dobby pass in flight, until the hub owner holds no live `view-action` record."
   - Summary: anchor's wait loop has no bound, so a hung view child stalls `lym fabric anchor` of the prime indefinitely.
   - Evidence: the loop polls every `anchorPassPoll` (2s) and has no deadline (`internal/fabriccli/anchor.go:29`, `:446-460`). D9 now leaves a timed-out child running.
   - This also changes `internal/fabriccli`, which Scope's In list does not name. The plan writer gets no cue that anchor's verb changes or needs a test, and no acceptance criterion covers it.

4. **LOW** — D9, "Past it the request stops waiting and the item shows the action as timed out", against D1's acceptance "the child's refusal still shows under its item".
   - Summary: a child that ends after the bound and refuses has nowhere to show its refusal.
   - The request has already answered "timed out", and the record names no later display. The operator then never learns whether the write was refused.
   - D1's rewording also dropped the clause "and shows its refusal" from the goroutine sentence.

5. **LOW** — D15 / D1, a path "a dev-mode server takes through `/hubs` is kept … marked as taken in dev mode".
   - Summary: an operator's own `lym view open --dev` from hub H hands H through `/hubs`, so H is marked. If H is not in the machine record, the next serve without dev mode drops it, and H disappears until `open` is run from H again.
   - The text also does not say whether re-posting an already-held, unmarked path in dev mode marks it. If it does, a dev script can take legitimate hubs off the list.

Throwaway repositories created: none.

Tool calls:
- grep of `internal/fabriccli/anchor.go` for a bound on the wait for passes in flight; my context showed only the loop body at lines 446-460, not the constant or any deadline.
