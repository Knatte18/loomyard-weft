# Measure a cold restore's sent bytes in each sandbox hub

`cold-restore-measure` · Note · research, shuttle

Measure how many bytes a sandbox hub's first restore with an empty agent cache sends, against tenter's `session_bytes` of 1048576.
Run `cold-restore-sent-bytes` showed a run cannot take this measurement itself, and was cancelled.

## Steps per hub

1. **Policy.** Copy lym's shipped tent policy into the hub's `_bolt/_tenter/grants.yaml`, keeping its budgets.
   Set `proxy.mode` to `log`, so a request past `session_bytes` is logged and passes.
   Point `proxy.events` at a file of this hub alone, such as `~/.local/state/tenter/<hub>-cold-restore-events.jsonl`.
   The operator approves it with `lym tenter approve` from a host shell outside every tent.
2. **Restore.** Empty the hub's directory under `~/.cache/lym-agent/`.
   In a fresh worktree with no restored output, start one tented session and run the language's restore once.
3. **Read.** Run `lym tenter events --summary <the hub's events file>`, sum the sent bytes over the hosts, and note any `session_bytes` event.
4. **Restore the policy.** Put the shipped policy back and approve it again.

| Hub | Repository | Language | Restore command | Cache variables |
|---|---|---|---|---|
| `lyt` | `lym-typescript` | TypeScript | `npm ci --ignore-scripts`, with no `node_modules` | `npm_config_cache={agent_cache}/npm` |
| `cs` | `lym-csharp` | C# | `dotnet restore LymCsharp.sln` | `NUGET_PACKAGES={agent_cache}/nuget-packages`, `NUGET_HTTP_CACHE_PATH={agent_cache}/nuget-http` |
| `sbone` | `lym-sandbox-onerepo` | Go | `go mod download` | `GOMODCACHE={agent_cache}/go-mod` |

The result is a table of hub, language, sent bytes and budget, and a proposed `session_bytes` for each language.
