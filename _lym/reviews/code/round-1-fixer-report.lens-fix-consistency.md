```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1–F5 change set against its surroundings.

1. **MEDIUM** — `_lym/landing/summary.md`, "Changes". The change description was left as it was and now contradicts the code in two places:
   - It says "`startPiecer` sets the wait to half of `beam.piecer_timeout_min`, leaving the piecer the other half". The wait is now also capped at the keep-warm cap and at 55 minutes, which gives 4m10s rather than 5m at the Claude defaults.
   - It says `TestPiecer_RunNotice` "asserts … a five-minute timeout for a ten-minute piecer, and the Claude tool-timeout phrase". The test now asserts `--timeout 4m0s`, and the phrase assertion is gone.
   - It also omits the new `PiecerDeps.KeepWarmCap` seam wired in `internal/beamcli/dobbyagents.go`.
   - "so a shorter `beam.piecer_timeout_min` shortens it" under "Design decisions" no longer always holds, since the keep-warm cap can bind first.

2. **MEDIUM** — "capped at the piecer's keep-warm cap" (`internal/dobbyengine/doc.go:264`, `docs/overview.md:2285`, the `template.yaml:23` comment, the `PiecerDeps.KeepWarmCap` comment). The code does not always hold this.
   - `shuttleengines.KeepWarm` takes the engine from `shuttle.engine` (`set.Lookup(cfg.Engine)` in `keepwarm.go`), not from the engine that `beam.piecer` resolves to (`seams.Shuttle.EngineName(choice)` in `startPiecer`).
   - When the two differ, a Claude piecer on a Codex-default hub gets a zero cap, so it waits up to 55 minutes and its cache goes cold. A Codex piecer on a Claude-default hub gets Claude's cap.
   - Either the cap should be resolved for the piecer's engine, or the text should say it is the cap of the hub's shuttle engine for the piecer role.

3. **LOW** — the `PiecerDeps` doc comment in `piecer.go` says "A nil Shuttle, Resolve or Level starts no piecer". The new `KeepWarmCap` field is called unguarded in `startPiecer`, so a nil value panics, and the sibling sentence and the `offerPiecer` guard do not cover it. The production wiring and the test fake both set it, so this is only a stale contract statement.

Tool calls:
- One Bash call: read `_lym/landing/summary.md` and grepped the repository for other statements of the nudge wait and keep-warm cap, neither of which my context held.

No throwaway repositories created.
