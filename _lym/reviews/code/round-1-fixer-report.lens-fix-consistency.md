```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the change set against its surroundings.

1. **MEDIUM**: `internal/loomcli/start.go:593`, the twin of the changed `docs/overview.md:1185` and `:2075`.
   - The `lym loom start --help` text still says it spawns "the detached Go runner or a Claude strand running the loom driver".
   - Both overview sites now say "an agent strand", so help and docs disagree.
   - `startLLMDriverArm` takes the engine from `c.driverStarter.EngineName(choice)` (`start.go:103`), so the help states a behaviour the code does not hold.

2. **LOW**: `_lym/landing/summary.md`, against the `docs/overview.md` edits.
   - The description's only driver-related or overview content is the provider-invariant bullet.
   - The change set now also rewrites two "Claude strand" statements about the `llm` driver, in the `start` step list (around line 1185) and the bootstrap bullet (around line 2075). Neither is mentioned.

3. **LOW**: `internal/loomcli/bootstrap.go:50`, another twin of the driver wording.
   - The comment still says "it would launch a Claude driver alongside the live Go one", while the llm driver's engine comes from its model-spec.

The F1 and F2 edits agree with their surroundings: no findings there.

Tool calls:
- One grep over `internal`, the docs and `PATTERN.md` for eager/`NewFinalize` comments and Claude-driver wording. My context only had searches limited to some packages or to other phrasings, which could not show all the twins.
