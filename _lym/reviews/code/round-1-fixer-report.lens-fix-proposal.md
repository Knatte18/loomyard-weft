```yaml
lens: fix-proposal
outcome: reported
```

no findings

- F1 (`LoadTapestryConfig`, `{Key: planLensesKey, Fans: lenses.FanList{cfg.Plan.Lenses}}`): I found no case where the proposal is wrong. `Plan.Lenses` is a `string` (`tapestry.go:57`), so wrapping it in a one-entry `FanList` is type-correct. `ValidateFanKeys` skips an empty entry (`fankeys.go:70-73`), so `""` still loads and turns the forks off. A one-entry list is never "empty", so the empty-list refusal cannot fire. The key name is `tapestry.plan.lenses`, because `configengine.KeyName(tapestryModule, planLensesKey)` composes the module and the key. A malformed `lenses.yaml` is now refused at tapestry load whenever `plan.lenses` is non-empty. `reviewer_fan` and the other fan keys already do the same, so this adds no new class of breakage. The gate over `./internal/loomengine` and `./internal/shedrecipe` passed, so no existing fixture sets an undefined fan.
- F2 (`planLensesSet` refusal text, `entries_planwrite.go:112`): the new way forward names `tapestry.yaml`, the run profile and `run_settings`, all of which can set the key. No test or doc pins the old message text; a grep for the old wording finds only the new line.

Tool calls made:
1. One `grep` over `*.go` and `*.md` for the old and new refusal wording and for a `lenses:` default in the loomengine templates. My context lacked whether any test or doc pins the old message. The template path I guessed does not exist, so I did not establish the default value of `plan.lenses`.

No throwaway repositories created.
