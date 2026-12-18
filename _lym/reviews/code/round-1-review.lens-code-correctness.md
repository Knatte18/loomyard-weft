```yaml
lens: code-correctness
outcome: reported
```

code-correctness lens: I ran each function and branch the diff adds or changes with concrete inputs, step by step.

Per function or branch, with the case I ran:

- **`runCmd` flag `--skill` (`internal/shuttlecli/run.go`)**
  - Omitted: `skills` is nil, so `Spec.Skills` is nil. `start` skips the skill-loader check (`len == 0`) and `loadSkillsThenPrompt` types the prompt alone. Correct.
  - `--skill scribe:prose --skill ly:board`: `StringArrayVar` keeps the order, and `Spec.Skills` gets `[scribe:prose ly:board]`. Correct.
  - `--skill ""`: `Spec.Skills` gets `[""]`. `Spec.validate` checks nothing about skills, and the load turn reports the name unknown and skips it with a warning. `lym shuttle open` behaves the same way and the run does not hang, so this is correct.
  - `--skill a,b`: `StringArray` does not split on the comma, so `a,b` stays one name. That matches `open.go`. Correct.
- **Engine without a skill loader (`run.go:646-648` in shuttleengine)**: `start` returns `shuttle: spec names skills [...]: &lt;err&gt;` before any strand exists. The CLI prints it through `output.ErrFields` with no identity fields. Correct.
- **Brokered (tented) caller**: `startBrokered` passes the normalized spec to `broker.Start`, and `strandbroker/client.go:193` copies `spec.Skills` into the request (`request.go:181`). The skills reach the host runner. Correct.
- **Skill the session did not load**: `settleLoadTurn` with `final=false` returns `Missing`, a second pass with `final=true` warns and skips. Correct.
- **Skill the provider does not know**: `settleLoadTurn` warns and skips it in the first pass (`run.go:1128-1129`) and does not ask for it again. Correct code, but the `cli.go` header describes it wrongly (finding 1).
- **Anchor-hidden branch**: unchanged. Only the Long text was cut, and the refusal message still gives the reason. Correct.
- **Envelope `died` / `api-error` fields**: unchanged code. The header statement matches the `fields` built in `RunE`. Correct.
- **Test row `SkillsInOrder` and the new assertion**: on the other rows `slices.Equal(nil, nil)` is true, and on the new row the order is checked exactly. Correct.
- **`resolveSessionScope` with the passed skills**: `sessionScopeFor` gets `spec.Skills` at `claudeengine.go:329` and `command.go:599`, so `scribe:prose` turns the `scribe` plugin on. Correct.

Findings:

1. **LOW · consistency · `internal/shuttlecli/cli.go:22`**: The header says "A skill the session did not load is asked for once more, then skipped with a logged warning." That is wrong for a skill the provider does not know: `settleLoadTurn` warns and skips it in the first pass and never asks again. Only skills reported `Missing` get the second pass. Evidence: `internal/shuttleengine/run.go:1128-1135` (Unknown is skipped at once, Missing is returned for the retry) and the `loadSkillsThenPrompt` doc at `run.go:866` ("A skill the provider does not know is skipped with a logged warning").

No throwaway repositories were created.

Tool calls:
1. `grep` of `settleLoadTurn` and of `Spec.validate`'s skill handling: needed to tell the unknown-skill path from the missing-skill path and to check how an empty name is validated. The manifest did not cover `settleLoadTurn`.
2. `grep` for `Skills` in the broker request and client: needed to confirm the brokered start carries `Spec.Skills`. The manifest stopped at `startBrokered`.
