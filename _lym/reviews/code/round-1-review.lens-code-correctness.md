```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the diff's changed functions and branches.

**Cases run**

- `Relay.Hand` with an item that has no sender (the run notice in `internal/beamcli/dobbyrelay.go:208`): the sender becomes `Deps.Sender`, the forward file's quote line names `<shortname>:RELAY`, and `send` reaches the `PostTagged` path. Correct.
- `Relay.Hand` with an item that already has a sender (relay.go:358 `mailInformation` passes `m.deps.Sender`): the sender is left as it is. Correct.
- `Relay.Hand` with an empty `Deps.Sender`: the sender stays empty, which is the old behaviour. In production it is never empty, because `dobbyRelay` fails if `relayengine.Sender` fails (dobbyrelay.go:54-57). Correct.
- `Relay.Hand` with a chase line whose question is already forwarded: the sender is set first, then the function returns nil early. Nothing reads the sender on that path. Correct.
- `Relay.Hand` when no orch is recorded: it returns `ErrNoOrchStrand` as before. The sender change has no effect. Correct.
- Other readers of the sender on the `Hand` path:
  - `send`'s `relayEntry.Asker` is set only for `KindQuestion`, which the dobby never hands. Every kind it hands is listed at dobbydeps.go:444-600.
  - `batchHeldNotice` and `offerAnswerer` run only from `forwardPost` (mailbox.go:313 and :330), never from `Hand`.
  - `holdOperatorHalt` (held.go) does not read the sender.
  - `forwardFileName` hashes only the line and the ID.
  
  So only the quote line changes. Correct.
- `tenterBudgetLine` when the event has a `start`: the line ends with the attribution text. Correct, and it matches the test's `attribution`.
- `tenterBudgetLine` when the event has no `start`: the line reads "tenter start , read from …". Tenter always writes `start` (tenter internal/proxy/events.go:118), so this needs an event from another writer. LOW.
- `tenterBudgetLine` for a `host_bytes` or `new_hosts` event with a "more events" suffix: the attribution sits before the suffix, as the test expects. Correct.
- `alertTenterBudgets` hub name, with the real `HubRoot = prime.HubPath`, for example `/home/knatte/Code/lym-test-LYMHUB`: `filepath.Base` gives `lym-test-LYMHUB`, not `lym-test`. Wrong (finding 1).
- `alertDestination` when a send fails: the cursor handling is unchanged, and `source` is a plain value passed through. Correct.

**Findings**

1. **MEDIUM, design.** `internal/dobbyengine/tenterbudget.go:137`. `budgetSource.hub` is `filepath.Base(d.geom.HubRoot)`, which is the hub container's directory name with the `-LYMHUB` suffix. So the alert says "the dobby of hub lym-test-LYMHUB" instead of the hub's name, `lym-test`, which is what the issue and the orch use.
   - Evidence: `internal/hubgeom/dobbygeom.go:59` sets `HubRoot: prime.HubPath`, and `internal/fabriclayout/hubpaths.go:35-39` defines `HubSuffix`.
   - The rest of the repo strips the suffix to get the hub name: `strings.TrimSuffix(filepath.Base(hubPath), fabriclayout.HubSuffix)` at `internal/creelcli/tenting.go:53` and `internal/fabricengine/clone.go:52`.
   - The test hides the bug: its fake `HubRoot` is `/hubs/lym-test`, without the suffix (`internal/dobbyengine/tenterbudget_test.go:131` in the diff).
   - Fix: trim `fabriclayout.HubSuffix`, or take the hub name from the wiring. Make the test fixture use a real `<name>-LYMHUB` path so it pins the trimmed name.
2. **LOW, design.** `internal/dobbyengine/tenterbudget.go:250-252`. An event with no `start` field renders "tenter start , read from …", the same kind of empty-field text this task removes from the forward's sender line. Tenter always writes `start`, so this needs an event from another writer. Fix: leave out the "tenter start" clause, or say the id is unknown, when `event.Start` is empty.

Tool calls (1):
- `grep` for `HubRoot:` and the `Geometry` definition. My context did not show where production sets `HubRoot`, so I could not tell whether its last path element carries the hub suffix.

No throwaway repositories were created.
