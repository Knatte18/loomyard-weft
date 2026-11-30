---
round: 1
focus:
  - "Comments naming a `Publish` row across `internal/loomcli` and `internal/shedrecipe`, `_test.go` files included (for example `wiring_test.go`, `rownotice_test.go`, `landingdeps_test.go`, `entries_simple_test.go`): does any comment still describe `Publish` or `NewPublish` as existing, against the board entry's fourth item? Tell such comments apart from test data that uses `Publish` as an arbitrary row name."
  - "The rewritten comments in `roundgate.go`, `wiring.go` and `recipe.go`: does each match what the code does now, including which constructors open the fabric pair eagerly, how each landing row receives `Env.Landing`, and who is handed the gate-key sources?"
  - "The provider-invariant bullet in `docs/overview.md`: check against the code that `shuttle.engine` and a model-spec select the engine as stated, and that review runs unchanged over any registered engine. Does other text in the execution-stack section still say or imply that shuttle runs Claude only?"
  - "`lym loom run --help` and the `lym` root `Long` text: are the named rows ones that spawn an agent through shuttle into a reed pane, and does any other help string (`Short`, `Long`, root or `loom` subcommands) still carry the task-tracker or incomplete-row-list wording the entry describes?"
  - "`_lym/landing/summary.md`: check each claim against the diff, including `no behavior changes`, the `Door` and `Blast radius` calls given that CLI help strings in Go source changed, and the statement about `docs/research/overview-and-loom-help-stale.md`."
---

Seed focus for round 1.
The range is one commit that edits prose, comments and help strings, so the questions are about completeness against the board entry's items and the accuracy of each new statement.
