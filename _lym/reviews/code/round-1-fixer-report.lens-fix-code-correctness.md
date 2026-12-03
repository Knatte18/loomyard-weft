```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the committed fix change set (b73c0276e, 657ba3376).

Traced with no defect found:
- `FirstSessionOf`'s new signature: its only callers are `accountpick.go` and its test, and both are updated.
- `AdmitTaskStart` on a failed read: every error return of `firstSessionKindAndModel` yields empty kind and model, so the reservation is `("", "")`.
- `dependent`: `Pending(task)` is the same rule the run's dependency wiring uses.
- `OverlaySettingLookup` with a module absent from `documents`: it falls through to the lower lookup.
- The fixer's red-check runs show the added test rows failing with their code broken.
- F8 is a pure substitution.

Findings:

1. **MEDIUM**: `internal/battencli/accountpick.go`, `firstSessionKindAndModel` (`modelspec.LoadRegistry(dirs)`), and the new sentence in `docs/reference/claude-accounts.md`. The run profile and run settings are laid over the setting lookup only, not over the model registry.
   - `models` has local-layer keys (`internal/modelspec/load.go:27-34`: `sonnet`, `opus`, `haiku`, `fable`, `sol`, `astra`, `luna` are all `CategoryNone`), so a task's `run_settings` or profile may set them. Seed-Child writes that document into the task's local layer.
   - Concrete input: `run_settings: {"models":{"opus":{...a different model or engine...}}}` on a darn task. `prepareRunSettings` returns `documents["models"]`, but `LoadRegistry(dirs)` reads only the prime's files. The reservation then names the prime's resolution of `opus`, and the `KeepsAccounts` check judges the wrong engine.
   - This leaves part of F2 unresolved, and the doc and function comment claim the settings are laid over. I did not run this input.

2. **LOW**: `docs/reference/claude-accounts.md`, "laid over the hub's, as Seed-Child lays them". The lower lookup is `SettingLookup(fabricengine.ConfigDirs(prime))`, which also stacks the prime's untracked local layer. No task worktree reads that layer.
   - Input: the prime's `darn.local.yaml` sets `writer: sonnet`, or its `shed.local.yaml` sets `driver_kind: llm`, and the task has no run settings for that module. The reservation then says sonnet, or nothing, while the run uses the hub value.
   - F2's Issue text names exactly this ("The prime's anchor also stacks the prime's own worktree and local files"). The function comment ("the settings prime reads") is accurate, but the doc's "the hub's" is not.

3. **LOW**: `accountpick.go`, `firstRunDriver`. It reads `shed.driver_kind` through the strict `SettingLookup` (`configengine.Load`, which errors when the base layer file is absent: `internal/configengine/config.go`, `!hasBase` → `missingBaseError`). The run's own seeding reads it through `childDriverKind` → `sheddriver.LoadConfig`, which the existing comments and test treat as tolerating an absent `shed.yaml` (I saw the doc "An absent file in every layer resolves the template").
   - In a hub with no `shed.yaml` base file and no run setting for `shed`, every task start would warn and reserve no kind or model, although the run itself seeds normally.
   - This is reachable only if hub reconcile has not written that file.

Tool calls:
1. grep of `configengine.Load` and `boardengine` `Dependencies.Pending`: neither body was in context.
2. grep for callers of `FirstSessionOf`, `engineAheadCheck` and `firstSessionKindAndModel`: no post-change caller search was in context.
3. grep of the `modelspec` config spec and the rest of `configengine.load`: the registry's layer categories and the strict base rule were not in context.

No throwaway repositories created.
