# Cap the piecer session's context at its launch

The piecer runs on the haiku alias, and Haiku workers are to stay under 100k tokens of context.
Nothing bounded that at launch: the stencil's reading limit, the cold one-stop prompt and `beam.piecer_timeout_min` stood in for it.
A launch spec can now carry a hard context cap, and the piecer sets it to 100k tokens whatever model `beam.piecer` names.

## What changes

- `shuttleengine.Spec` gains `ContextCap`, in tokens.
  Zero leaves the provider's own window, and a negative value is refused in `Spec.validate`.
- The claude engine writes a cap above zero as Claude Code's `autoCompactWindow` setting in the run's `settings.json`.
  `Prepare` refuses a cap below 100k, the smallest window Claude Code enforces, before it writes any artifact.
- The codex engine passes `model_auto_compact_token_limit` on the launch line, set to nine tenths of the cap.
  Codex compacts once the context reaches its limit, so a limit equal to the cap would compact only after the cap was met.
- `dobbyengine.PiecerSpec` sets `ContextCap` to `piecerContextCap` (100,000).
- `docs/overview.md` and the `dobbyengine` package doc state the launch cap.

## Design decisions

- The cap sits on the launch spec, not in a model-spec parameter or a config key, so any cold agent can take one and the bound holds without the stencil.
- A claude cap below 100k is refused, not clamped: Claude Code would read it as 100k, and a silently different bound is worse than a failed launch.
- The 9/10 share for Codex is a judgment call, not a measured figure.

## Check by hand

- Whether nine tenths of the cap is the right Codex compaction share.
  Codex compacts at `model_auto_compact_token_limit`, so the context can still pass the limit between a turn's start and its compaction.
  No test launches Codex or Claude Code to see the session compact; the tests pin the settings key and the launch line.
  Nothing tests the nine-tenths derivation in `codexengine.go` either:
  `command_test.go` hands `autoCompactTokens` to the launch line directly, and no test runs the Codex `Prepare` with a `ContextCap`.
- A live piecer launch on each engine, to see the compaction fire near the cap.

## Merge danger

**Door:** two-way
**Blast radius:** piecer
