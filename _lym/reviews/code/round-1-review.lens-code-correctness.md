```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I traced each function and branch the diff adds or changes with concrete inputs.

**Functions and branches checked:**
- `gatecli.FarmMachines`, with no farm-machines directory: `listPairedFarmMachines` returns nil, so the list is empty and the error is nil. Correct.
- `gatecli.FarmMachines`, with one record holding "not json": `listsHub` errors, so `RecordCause` is set and `PairedWithHub` is false. The other machines are still listed, in name order. Correct.
- `gatecli.FarmMachines`, with the record listing another hub: `PairedWithHub` is false and there is no cause. Correct.
- `gatecli.hubFarmMachines` after the refactor onto `listsHub`: same keep and skip results as before. Correct.
- `viewcli.readFarm`, with no machine: returns the zero `FarmFacts`. Correct.
- `viewcli.readFarm`, with an unpaired machine: the throttle is not read and the row carries `SSHAddress`. Correct.
- `viewcli.readFarm`, with a host whose characters the directory name replaced (an IPv6 address): `net.JoinHostPort` gets the replaced form with no `:`, so it adds no brackets and the pair command it builds is unusable. The change description concedes this. See finding 3.
- `hubview.farmPanel.Render`, with no machines: shows the unpaired message. Correct.
- `hubview.farmPanel.Render`, with machines but none paired with the hub: returns before `readFarmState` and lists each machine with its pair command, or with its cause when its record does not read. Correct.
- `hubview.farmPanel.Render`, with a paired machine and `readFarmState` failing: shows the cause, the state is down and `Down` is empty. Correct.
- `hubview.farmPanel.Render`, with a paired machine and the queue's host matching: `connectedRow` returns an index into `facts.Machines`, which lines up with `page.Machines` because every machine is appended. Correct.
- `readFarmState`, listener not live and no `BindCause`: idle, empty reason, nil queue. Correct.
- `readFarmState`, listener not live with a `BindCause`: down with the bind cause. Correct.
- `readFarmState`, live listener with a missing state record: `DownReason(true)` on the zero `State` says no farm is connected, so down. Correct.
- `readFarmState`, live listener whose queue read fails: down or up is returned with the error, and the panel then forces down. This matches the old behaviour (`Up = err == nil &amp;&amp; …`), so it is not a regression.
- `connectedRow`, with zero, one or two paired machines among unpaired ones: only paired rows can match, and a lone paired row is picked. Correct.
- `checkMachine`, throttling an unpaired machine: refused. Correct.
- `serveHeader`, idle hub: shows `farm idle`. Correct.
- `serveHeader`, a `Held` or `ReadState` error: the same error is reported twice in `GateCause`. See finding 1.
- `serveHeader`, a queue read error while the listener is up: the header says `farm down`. This matches the panel's handling.
- `gateRows`, with 12 ended runs (one failed, ten passed, one passed and older, one past the window): the window filter runs first, then the sort by rank and then by start descending, then the cap of ten. Result: the failed run plus the nine newest passed runs. Correct, and the cap is applied after the ordering.
- `gateRows`, with no ended runs: `ended[:min(0,10)]` is an empty slice. Correct.
- `endedRank`, outcome `no-verdict`: ranks with the passed runs (outcomes are passed, failed or no-verdict per `gateslot/runlog.go:98`). This is consistent with the board entry, which names only failed and blocked. Not a defect.
- `gateRunsPanel.Render`: reads only `request.Hub`, and the status filter runs after the cap. Correct.
- `InboxItems`: sets `Strand` on asking items. Correct.
- `InboxItem.key`: for an asking item it is `asking/&lt;slug&gt;/&lt;strand&gt;`, so two sessions of one run no longer share a key. Correct.
- `checkAction(open-pane)`, prime session with `slug=""` and a matching strand: the item is found, the directory is the prime, the owner is `HubOwner` and the key is `asking//ly:orch`. Correct.
- `checkAction(open-pane)`, a strand that asks nothing: refused, but the message reads "no asking item of the run  waits now", with an empty run name. See finding 2.
- `checkAction`, other kinds with `slug=""`: still refused, so earlier behaviour is kept. Correct.
- `checkAction(open-pane)`, run session with a slug: runs in the run's task worktree and is registered under the slug. Correct.
- `actionDir`, with `slug=""`: returns the prime. `checkRunAction` refuses an empty slug before it calls `actionDir`, so that branch is unaffected. Correct.
- `reed window .` run as a child in `request.dir`: `filepath.Abs(".")` resolves to the child's working directory. Correct.
- `askingSessions`, idle orch (awaiting input) next to a webster session with cause ask: only the webster session is returned, and live is true. Correct.
- `askingSessions`, dead sessions only: nothing returned, live is false. Correct.
- `inbox.html` open-pane form: carries both slug and strand, sits inside the fieldset that `OwnerRefusal` disables, and has a status div. Correct.
- `farm.html`, unpaired machine row: shows the cause when there is one, otherwise the pair command. The state, switches and elsewhere line are gated on `HubPaired`. Correct.

**Findings:**

1. **LOW, design.** `internal/hubview/header.go:165-170`. The header joins `gateErr` and `farmErr`, but both come from the same reads. `readHubGate` already calls `readFarmQueue` (`gateruns.go:184-185`), and that function calls `farmlisten.Held` and `ReadState` again (`gateruns.go:189-197`). `readFarmState` makes the same `Held` and `ReadState` calls and also calls `readFarmQueue`. So a failing listener lock or state record shows its cause two or three times in `GateCause`, and each header refresh runs those reads twice. Fix: take the farm's error from one source only, for example by leaving `farmErr` out of the join, or by keeping `readFarmState`'s own `Held`/`ReadState` error and not joining its queue error.

2. **NIT, design.** `internal/hubview/actions.go:370`. When an open-pane action names a prime session that no longer asks, the refusal reads "no asking item of the run  waits now", with an empty run name. Fix: for a `KindAsking` item, name the strand (`form.Get("strand")`) in the message when the slug is empty.

3. **LOW, design.** `internal/viewcli/farm.go:49`. `SSHAddress` is built with `net.JoinHostPort` from the host part of the directory name. For a host whose characters the directory name replaced, such as an IPv6 address, the host has no `:`, so it gets no brackets and the pair command the panel shows cannot pair the machine. The change description accepts this as a design decision, so its weight is low. Fix: build the address from the SSH destination the machine's record holds, if it has one.

I created no throwaway repository.

Tool calls:
- Grep for outcome constants in `gateslot`, and read of `hubview/farm.go:128-222`: I needed the set of outcome values for `endedRank`, and the unchanged middle of `Render` for the `connectedRow` index alignment.
- Grep for the outcome strings tier runs write: to confirm passed, failed and no-verdict are the only ones.
- Grep of `readHubGate` for `readFarmQueue`: to confirm the duplicate read behind finding 1, which my context did not show.
