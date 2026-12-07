```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the review's proposed changes that the fixer carried out.

**MEDIUM: the F1 cap follows `shuttle.engine`, not the engine the piecer launches on.**

- **Changed text:** `piecerKeepWarmCap` in `internal/beamcli/dobbyagents.go`, and "capped at the piecer's keep-warm cap" in `docs/overview.md`, `internal/dobbyengine/doc.go` and `template.yaml`.
- **Evidence:** `shuttleengines.KeepWarm` looks up `set.Lookup(cfg.Engine)` (`internal/shuttleengines/keepwarm.go`). The piecer launches on `choice.Engine` from `beam.piecer`, and falls back to the default only when that is empty (`internal/shuttleengine/engineset.go:81-85`).
- **Failing case:** with `shuttle.engine: codex` and `beam.piecer: haiku` (a Claude piecer), `Codex.KeepWarmCaps` returns 0 (`codexengine.go:449`). `startPiecer` then waits `min(timeout/2, 55m)`, which is 5m0s at the default. That reaches Claude's 5m prompt cache lifetime, so F1's defect ships and the docs' "piecer's keep-warm cap" is false.
- **Reverse case:** a Codex piecer on a Claude hub is capped at 250s although its engine keeps nothing warm. This only shortens the wait.
- **Possible change:** `startPiecer` already holds `engine`, so the seam could take it and resolve that engine's cap. `KeepWarm` takes no engine argument, so this needs a resolver variant. `PATTERN-daemon-wakeups` asks for the one keep-warm resolver "for the caller's role".

I found nothing against the proposals for F2, F3, F4 or F5 beyond the F5 wording above.

No throwaway repository was created.

Tool calls:
- One `grep` over `engineset.go`, `open.go`, `run.go` and `codexengine.go`: my context did not show how a model choice selects the launch engine, or what Codex returns as its cap.
