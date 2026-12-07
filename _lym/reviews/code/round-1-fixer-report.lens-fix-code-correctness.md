```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code the fix changed (fix-code-correctness lens).

**Finding 1: LOW**
- **Changed text:** `internal/beamcli/dobbyagents.go` `piecerKeepWarmCap`, and the "capped at the piecer's keep-warm cap" wording in `internal/dobbyengine/doc.go`, `docs/overview.md` and `internal/dobbyengine/template.yaml`.
- **Summary:** The cap comes from the `shuttle.engine` engine, not from the engine the piecer launches on, which `beam.piecer`'s model choice decides.
- **Evidence:**
  - `internal/shuttleengines/keepwarm.go` `keepWarmWith` does `set.Lookup(cfg.Engine)`, while `startPiecer` takes its engine from `seams.Shuttle.EngineName(choice)`.
  - With `shuttle.engine` set to Codex and the default `beam.piecer: haiku` (a Claude piecer), the cap is 0. The wait is then `min(timeout/2, 55m)`, which is 5m at the defaults and reaches Claude's 5m cache lifetime, so F1's defect remains in that setup.
  - The reverse mix only shortens a Codex piecer's wait, which does no harm.
  - The existing resolver offers no per-engine entry point, and F1's fix named this resolver.

Everything else held when run step by step:
- **Cap arithmetic:** at the defaults, `min(5m, 55m)` capped at 250s gives `4m10s`. A zero cap leaves `min(timeout/2, 55m)`. A timeout of 1 minute gives 30s.
- **Failed lookups:** an unreadable shortname gives `:piecer`, which `Parse` rejects, so the resolver returns its 250s fallback and logs it at Debug. A config or engine failure does the same.
- **Callers:** both `PiecerDeps` constructors set `KeepWarmCap`.
- **Changed test:** `TestPiecer_RunNotice` failed with the keep-warm line broken.

Throwaway repositories created: none.

Tool calls:
- One Bash call read `agentname.Parse`, looked for the `KeepWarmCaps` implementations and read `DefaultAwaitCap`. My context did not show the parse rules or the fallback value.
