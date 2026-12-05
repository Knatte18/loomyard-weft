# Cap a cold agent's context at launch, and cap the piecer at 100k tokens

The piecer runs on `haiku` by default, and Haiku workers are meant to stay under 100k tokens of context.
Until now nothing at launch enforced that.
The bound rested on the piecer stencil's reading limit, its one-stop prompt and `beam.piecer_timeout_min`.
This change makes the bound a launch setting the provider enforces, whatever the prompt says.

## What changes

- `shuttleengine.Spec` gains `ContextCap`, the most tokens the session's context may hold.
  Zero leaves the provider's own window, and spec validation refuses a negative value.
- `claudeengine` writes the cap into the run's `settings.json` as Claude Code's `autoCompactWindow`, so the session compacts before its context fills that window.
  Claude Code reads any window under 100k tokens as 100k, so `Prepare` refuses a smaller cap before it writes anything, rather than launching with a bound other than the one asked for.
- `codexengine` passes the cap on the launch line as `-c model_auto_compact_token_limit=<cap>`.
- `dobbyengine.PiecerSpec` sets the cap to 100k tokens.
  Claude Code compacts before the context reaches the window, so a piecer's context stays under 100k on any model `beam.piecer` names.
- The dobby package doc and `docs/overview.md` describe the piecer's cap.

A spec that sets no cap launches exactly as before.
The `autoCompactWindow` key is omitted at zero, and the settings golden is unchanged.

## Design decisions

- The cap is a launch-spec field, not a model-spec parameter.
  `contracts/specs/llm-model-spec.md` keeps context size out of the model-spec notation.
  A cap bounds one role's session, not the model it runs on.
- The piecer's cap is a constant in `dobbyengine`, not a `beam.yaml` key.
  The bound comes from the rule for Haiku workers, and no setup has needed another value.
- 100k is the smallest window Claude Code enforces.
  Compaction starts before the window fills, so a 100k cap keeps the context under 100k.

## Tests

- `TestSpec_Validate` gains a row that refuses a negative cap.
- `TestPrepare_ContextCapReachesSettings` (claudeengine) checks three cases.
  No cap leaves `autoCompactWindow` out, a 100000 cap writes it, and a 99999 cap is refused with no artifacts written.
- `TestBuildLaunchCmd` (codexengine) pins the `model_auto_compact_token_limit` setting on the full launch line.
- The piecer start test in `dobbyengine` asserts that the started spec carries a 100000 cap.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
