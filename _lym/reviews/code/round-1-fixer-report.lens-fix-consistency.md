```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of this round's change set (F1, F2, F4, F5, F6, F7).

1. **LOW**: `hubgeom.EnvEntries` and `languageconfig.RenameCheckRunnerWithEnv` (F2), with the new `doc.go` sentence "In a hub a check runs with the variables of the env module, as the implementer that runs the tool does."
   - **Summary:** the check still does not get the environment a strand pane gets, because it omits the forced .NET build-server switches.
   - **Evidence:** panes export `proc.BuildServerOffEnv` and drop module variables of those names (`internal/reedengine/panebin.go:65-87`, `internal/envconfig/doc.go:13-14`), and gate runs do the same (`internal/gatecli/run.go:988`). The new runner appends `os.Environ()` plus the raw module entries, so a `dotnet`-based check can leave MSBuild servers running. A module value for one of those switches also reaches the check but not the agent.

2. **LOW**: the same F2 change against `internal/envconfig/template.yaml` line 1.
   - **Summary:** the template's list of processes that receive `env.vars` was not extended to the rename checks.
   - **Evidence:** it reads "gate tiers and the shared build, Drift capture and compare, and agent sessions". The rename check is now a further consumer, run by lym itself outside any of these.

I found nothing else. The other places that mention `rename_checks` (`template.yaml`, `docs/python-hub.md`, `loom-plan-spec.md`, `PATTERN-gate-slot`) still agree with the change.

Extra tool calls (no throwaway repository was created):
- grep for `rename_checks` and related names: to find sibling text my context had not shown.
- Read of `template.yaml`, `docs/python-hub.md`, `loom-plan-spec.md` and a PATTERN grep: only their match lines were known.
- grep for `BuildServerOffEnv`: to see where the pane environment applies the switches.
