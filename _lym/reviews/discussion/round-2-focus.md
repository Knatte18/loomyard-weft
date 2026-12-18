---
round: 2
exclude_lenses: []
focus:
  - "Codex writable roots in decision-record.md D4: check that the record states a mechanism by which a Codex session's writable roots name only its own hub's agent cache, given that the shipped `internal/shuttleengine/codexengine/template.yaml` list is static and `configuredWritableRoots` in `internal/shuttleengine/codexengine/config.go` expands only a leading `~/`. Settle whether the mechanism keeps the record's PATTERN-lym-files and PATTERN-engine-parity constraints and D4's per-hub bound."
  - "Acceptance criteria in decision-record.md: for each Decision that asks for a test, check that its tier is the lowest that fits under PATTERN-test-speed and that it extends an existing table or test where one already covers the behaviour, as the test-economy rule asks. Name the existing test it extends, or the new behaviour that admits a new test."
  - "Cache creation and resolved PATH in decision-record.md D4 and D6: check that every place that creates the cache or builds a start's `PATH` (the host-started code run, the session and revival pane line built by `Confinement.LineWithEnv` in `internal/tenting/paneline.go`, and `createGoCachesAhead` in `internal/shuttleengine/tenter.go` ahead of an engine's Prepare) takes the new source the record names."
  - "D10 refusal path in decision-record.md: check that the record names the site that produces the refusal for a missing layer under `required: true` on an agent start, and that the criterion's test sits on that path."
  - "Bounds in decision-record.md D4, D9, D10 and D13: for each guard added, removed or bypassable, check that the Decision states what it lets through and what bounds it, including tool config files under a tool home inside the cache, a cold restore against the shipped `session_bytes`, an approved copy without `required: true`, and a hub run by more than one machine."
  - "Deferred facts in decision-record.md Open risks and Constraints: check that no fact the C# and Rust rows of D5 rest on is left to be found later, and that each tool fact states its observed result and its pin."
---

Round 1 left design findings on all six areas. Round 2 checks the fixes and the settled remainder. No lens is excluded: `walkthrough` ran with no findings but has not yet read the fixed text.
