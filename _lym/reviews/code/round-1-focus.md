---
round: 1
focus:
  - "Scope against the answer key: the entry asks for a launch cap a cold agent takes and the piecer setting it below 100k; check `PiecerSpec` sets `ContextCap` and that the value it sets keeps the piecer below 100k, not at it, given the 100k floor `claudeengine` enforces."
  - "internal/shuttleengine/claudeengine/settings.go and claudeengine.go: `autoCompactWindow` is written only when the cap is above zero, and the floor refusal runs before any artifact is written; check the refusal's boundary (cap equal to the floor, cap below it, zero) and that the Claude path of a spec with no cap yields a settings document byte-identical to before."
  - "internal/shuttleengine/codexengine/command.go and codexengine.go: `model_auto_compact_token_limit` rides the launch line when the cap is set; check quoting through `sh.Quote`, that an uncapped spec leaves the line unchanged, and that every other engine or launch path that builds a `Spec` or calls `buildSettings` was updated for the new parameter."
  - "internal/shuttleengine/spec.go: `Spec.ContextCap` doc says an engine whose provider cannot enforce the value refuses it before writing anything; check each engine in `internal/shuttleengine` that takes a `Spec` either realizes the cap or refuses it, so a capped spec is never silently run uncapped."
  - "Docs: `docs/overview.md` and `internal/dobbyengine/doc.go` claims about the cap against the code (provider compaction behavior, 100k, whatever the model); check the repository's constraints document for docs the change should have touched, and that no new prose names the tooling that wrote the change."
  - "Tests (test economy): `settings_test.go`, `command_test.go`, `spec_test.go` and `piecer_test.go` additions; check for tautological expectations computed from the constant under test, duplicated coverage, and any assertion widened in a test that exists at the review base."
---

Seed focus for round 1, set from the decision record's one entry and the committed diff against `1946d5254`.
