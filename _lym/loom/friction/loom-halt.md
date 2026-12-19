loom halted blocked at Darn-Write

```
# Stop: cold-restore sent bytes not measured in the sandbox hubs

No measurement was taken and nothing changed in the repository.
A cold restore in `lyt`, `cs` and `sbone` has to run in a tented session under a `mode: log` policy, and neither that policy nor its approval exists yet.
Writing a hub's `_tenter/` and approving it from a host shell are operator steps,
and no tented session in those hubs can be started from here.

The budget to measure against is `session_bytes: 1048576`, from the `lym-agent` grants fixture of tenter v0.16.0.

## Measurements still owed

Each hub needs the same three steps, run in order on the machine that owns it.

1. **Policy.** Copy the `lym-agent` grants into the hub's `_bolt/_tenter/grants.yaml`, keeping its budgets.
   Set `proxy.mode` to `log`, so a request past `session_bytes` is logged and passes.
   Point `proxy.events` at a file of this hub alone, such as `~/.local/state/tenter/<hub>-cold-restore-events.jsonl`.
   Approve it with `lym tenter approve` from a host shell outside every tent.
2. **Restore.** Empty the hub's agent cache, its directory under `~/.cache/lym-agent/`.
   In a fresh worktree with no restored output, start one tented session and run the language's restore once.
3. **Read.** Run `lym tenter events --summary <the hub's events file>`.
   Sum the sent bytes over the hosts, and record any `session_bytes` event logged.

| Hub | Repository | Language | Restore command, in the tented session | Budget |
|---|---|---|---|---|
| `lyt` | `lym-typescript` | TypeScript | `npm ci --ignore-scripts`, with no `node_modules`, under `npm_config_cache={agent_cache}/npm` | 1048576 |
| `cs` | `lym-csharp` | C# | `dotnet restore LymCsharp.sln`, under `NUGET_PACKAGES={agent_cache}/nuget-packages` and `NUGET_HTTP_CACHE_PATH={agent_cache}/nuget-http` | 1048576 |
| `sbone` | `lym-sandbox-onerepo` | Go | `go mod download`, under `GOMODCACHE={agent_cache}/go-mod` | 1048576 |

The report the measurements feed is a table of hub, language, sent bytes and budget,
and a proposed `session_bytes` for each language whose restore passes the budget.
No figure exists for any row yet.

## Way forward

Write and approve the three measuring policies as step 1 says.
Then record with `lym loom decision add` the measurement calls the run may make, and their limits,
and run `lym loom resume`; the resumed run reads each hub's events file and writes the table.

## Merge danger

**Door:** two-way
**Blast radius:** none; way forward: record the answer with "lym loom decision add", then run "lym loom resume"; once the task's scope is closed, record the call instead as a ruling with "lym loom decision rule", saying the scope is closed and filing only work the run does not do as a board note in the task's project, then run "lym loom resume"
```

producer: Darn-Write
state: blocked
anomaly: escalation-to-human
history_entries: 6
trace_file: /home/knatte/Code/loomyard-LYMHUB/cold-restore-sent-bytes/.lym/logs/trace-20261219T162110Z-208b30462737db2a-2282184.log

history:
- Preflight / done / 2026-12-19T16:21:02Z
- Record-Write / done / 2026-12-19T16:21:06Z
- Drift-Baseline / skipped / 2026-12-19T16:21:10Z
- Drift-Await / skipped / 2026-12-19T16:21:13Z
- Drift-Expect / skipped / 2026-12-19T16:21:17Z
- Darn-Write / stuck / 2026-12-19T16:34:55Z
