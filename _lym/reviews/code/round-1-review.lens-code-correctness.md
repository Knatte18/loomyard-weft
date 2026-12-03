```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes with concrete inputs.

**Functions and branches checked**
- `FirstSessionOf`, darn, drift off: Preflight and Record-Write start without a session; Drift-Baseline, Drift-Await and Drift-Expect skip to their `on_done`; it returns Darn-Write and `darn.writer`. Correct.
- `FirstSessionOf`, darn, drift on: Drift-Baseline and Drift-Await start without a session, then it returns Drift-Expect and `drift.expect_model`. Correct.
- `FirstSessionOf`, tapestry, undiscussed: the Motif block gate holds, `on_done` goes to Discussion-Write, and it returns that row. Correct.
- `FirstSessionOf`, tapestry, discussed: the block gate does not hold and the walk follows the expanded block's `SkipTo` to Jacquard. Jacquard's `always` gate holds, and Preflight, Record-Seed, Ahead-Check and Ahead-Await pass. Drift-Baseline is skipped. With split off, Parts-Write and Parts-Plan-Write are skipped by `OnDone` and Plan-Write's `!= true` gate holds. It returns Plan-Write. Correct, matching `shedengine/producer.go:148` skipTarget.
- `FirstSessionOf`, jacquard with `jacquard.plan.split: true`: it returns Parts-Write. Correct.
- `FirstSessionOf`, sampler, arras, raddle, motif, pawl, hardener: it returns none at Sampler-Session, Discussion-Write or Raddle-Write by discussed, Raddle-Write, Discussion-Write, BeamUp and Harden-Bouncer respectively. Correct by the tables.
- `FirstSessionOf` with an unknown recipe name: `parseEmbeddedRecipe` errors and the error is returned. The code is correct, but `AdmitTaskStart` now holds the start on it (F2).
- `FirstSessionOf` with an `on_done: ""` target or an unknown row: found is false. Correct. The routing-loop guard bounds the walk at the row count. Correct.
- `FirstSessionOf` reaching Ahead-Check: it treats the row as starting without a session. That is wrong for a run planning ahead (F1).
- `FirstSessionOf` with the `discussed` flag answering the undiscussed gate: it diverges from the real seam (F3).
- `rowGateHolds` with a block row and an unknown `block_gate`: the error propagates. Correct.
- `rowGateHolds` with a `budget.&lt;Segment&gt;` operand: `Env.Segments` is nil, so it would error. No walk reaches such a row before a session row in any embedded recipe. Correct today.
- `rowGateHolds` with a setting that is not a bool: the evaluate error propagates, and the start is refused (F2).
- `firstSessionKindAndModel` when board open fails, the entry is missing, or the setting, parse, registry or resolve step fails: each returns an error and the start is refused with a backoff (F2).
- `firstSessionKindAndModel` with an empty setting: it returns the row and model `""`. For darn this branch claims behaviour the run does not have (F4).
- `firstSessionKindAndModel` with a setting that is not a string: the value is silently treated as empty (F5).
- `firstSessionKindAndModel` with a Codex model-spec such as `sol`: it reserves a Claude account session on `gpt-6.1-sol` (F6).
- `firstSessionKindAndModel` with `opus[medium]`: it resolves `Model` to `opus`. The launch records `modelKey(spec.Model)`, which is `opus` through `NewModelChoice`. Kind and model match. Correct.
- `AdmitTaskStart` on an engine without the account capability: it admits before reading anything. Correct.
- The `shedrecipe` registry constants and the loomengine and driftengine `ModelKey` vars are pure renames, with the same strings. Correct.

**Findings**

- **F1 — MEDIUM, design.** `internal/shedrecipe/sessionrows.go:36-45` (sessionlessStartEngines `engineAheadCheck`).
  The table lists AheadCheck as starting without a session. The recipe says otherwise: once its snapshot wait ends, a run with an unlanded dependency gets one check session on `jacquard.plan_ahead.check_model` (`contracts/recipes/jacquard-recipe.yaml:868-879`).
  Dobby starts such runs, since `countsAhead` covers `DependencyPending` and `AheadMarked` (`internal/dobbyengine/starts.go:603`). For a plan-ahead jacquard or discussed tapestry task, the reservation is therefore Plan-Write on the plan model, while the first launch is Ahead-Check on the check model.
  This breaks the table's own contract that "a row of the first kind passes at a run's start with no agent session" (`shedrecipe/doc.go` hunk).
  Fix: drop AheadCheck from the sessionless table, so the walk reserves with no kind or model there, or tell the reader whether the task has a pending dependency.

- **F2 — MEDIUM, design.** `internal/battencli/accountpick.go:91-94` (`AdmitTaskStart` calling `firstSessionKindAndModel`).
  Every reader failure now refuses the start. That covers a board open error, an unknown or unsupported recipe name, a strict config load failure (`configreg.SettingLookup` loads strictly), a gate setting that is not a bool, and a model-spec that does not parse or resolve.
  `admitStart` turns that error into `refusedStart` with a backoff (`internal/dobbyengine/starts.go:628-631`). The task then never starts, and the run's own refusal with its way forward never shows. For example, `unsupportedChildRecipeRefusal` in `wire.go` and the gate-evaluate way forward in `entrygate.go:2250` are never reached.
  Before the diff, these starts were admitted and the run halted with its own way forward. The reservation's kind and model only tune the rating, and the reader's own design already falls back to "no kind or model" when unsure.
  Fix: on a reader error, log it and reserve with an empty kind and model, instead of failing the admission.

- **F3 — LOW, design.** `internal/loomrecipe/firstsession.go:43` (`SeedDiscussedRecord: func() (bool, error) { return discussed, nil }`).
  The run's real seam passes over the Motif block exactly when the board holds a stored decision record for the run (`internal/loomcli/discussionrecord.go:59-67`, `board.DecisionRecord` found). It does not read `task.Discussed`.
  An entry flagged discussed but holding no stored record makes the real run enter Discussion-Write, while the reader reports Plan-Write or Raddle-Write. An entry holding a stored record without the flag diverges the other way.
  Fix: answer the gate from whether the board holds the entry's stored record, the same test the run's seam makes.

- **F4 — LOW, design.** `internal/battencli/accountpick.go:118-121` and the doc comment at `:108`, "The model is empty when its setting is empty, which defers to the provider's default".
  For darn this is untrue: `DarnTable` refuses an empty writer (`internal/darnengine/spec.go:123-126`, and `modelspec.Parse("")` errors at `internal/modelspec/parse.go:41-43`). The run halts instead of launching on a default.
  Where an empty model does launch, it records `unnamedModelKey` `"default"` (`claudeengine/statusline.go:24,71-76`), not `""`. The reservation `{kind, ""}` then misses the launch's kind-and-model rate key.
  Fix: return the model the launch records, `"default"`, or no kind or model, and correct the comment.

- **F5 — LOW, design.** `internal/battencli/accountpick.go:117` (`text, _ := value.(string)`).
  A model-spec setting holding a value that is not a string, such as a number or a mapping from a mistyped layer, is silently read as empty. The reservation then goes out as kind-only with no error.
  Fix: refuse a value that is not a string, naming the key, or treat it as unknown and reserve with no kind or model.

- **F6 — LOW, design.** `internal/battencli/accountpick.go:130-135`.
  The resolved engine is never checked. A writer model-spec that resolves to Codex (`sol`, `astra`, `luna` or an escape form) reserves a Claude account session with kind Darn-Write and model `gpt-6.1-sol`. That session never runs on a Claude account, and a later Claude launch of the worktree takes the reservation in its place.
  Fix: reserve with no kind or model, or skip the kind and model, when `resolved.Engine` is not the keeper's engine.

**Tool calls**
- Shed skip routing, the `SeedDiscussedRecord` wiring sites, the darn writer's model resolution and the darn template: my context lacked the real skip target rule, the run's seam and the writer default.
- `darnengine/spec.go:118-140`, `modelspec.Parse`, `loomcli` `seedDiscussedRecord` and `NewModelChoice`: my context lacked how the run treats an empty writer, what the discussed seam keys on, and what model string a launch records.

No throwaway repositories were created.
