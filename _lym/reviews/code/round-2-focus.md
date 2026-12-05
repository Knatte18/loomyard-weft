---
round: 2
focus:
  - "internal/shuttleengine/codexengine/codexengine.go where `autoCompactTokens` is set from `spec.ContextCap`, with `command.go` and `internal/dobbyengine/piecer.go`: does a Codex session capped at the piecer's 100k stay below 100k, given that `model_auto_compact_token_limit` is the count at which Codex compacts? Check that `Spec.ContextCap`'s contract in `spec.go` and the piecer's comments agree with what the Codex launch line carries."
  - "docs/overview.md shuttle section and the piecer paragraph: does the text say what each engine writes for a spec's context cap (Claude's `autoCompactWindow`, Codex's `model_auto_compact_token_limit`), Claude's refusal of a cap below 100k, and the Codex value rule exactly as the code applies it?"
  - "internal/shuttleengine/claudeengine/settings_test.go: do the tests covering the context cap and the advisor setting still fail if the floor refusal or the `autoCompactWindow` key write breaks, and does the diff add any test duplicating another's coverage?"
---

Focus points name where to look; they do not limit what the review may report.
