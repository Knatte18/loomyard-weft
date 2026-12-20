## Goal

```markdown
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

## Plan (operator, 2026-12-19)

A run cannot take the measurement above, since it needs `lym tenter approve` from the operator's terminal twice per hub.
Build the measurement into lym instead, so a run takes it with no operator step:

1. A lym verb or a tier test that runs one language's cold restore inside a tent of its own, with an empty agent cache under a temporary directory
   and an events file of its own, and reads the sent bytes per host from tenter's events.
2. It must not loosen any tent an agent runs in: no edit of a hub's own `_tenter/`, no grant that widens agent reach, no approval step.
   If tenter allows no such tent without an approval, stop and say so in the change description, naming what tenter would need.
3. Run it once per language of the table, on the hub's gate host, and commit the results as a report under `docs/benchmarks/`:
   hub, language, sent bytes, budget and a proposed `session_bytes` per language.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - agent-home-row-not-agent-view (class consistency, severity MEDIUM, open in rounds 1)
  - events-file-writable-by-restore (class design, severity MEDIUM, open in rounds 1)
  - nuget-node-count-claim-unmeasured (class design, severity MEDIUM, open in rounds 1)
  - udp-unfenced-uncounted-unstated (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
