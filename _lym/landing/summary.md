# Risk rank lays the whole loom.code block of its review profile

A change's risk rank (`gate.risk`) now lays every `loom.code` key of the run profile its level names, not only the bounce budget.
Before, `high_profile` and `low_profile` carried `loom.code.max_bounces` and `loom.code.hard_max_bounces` alone.
A low-risk change therefore still got the run's full reviewer model and fan.
Now each key the profile's block holds under `loom.code`, such as `reviewer_model` and `reviewer_fan`, replaces the run's own value of it.
That holds for a value the run's profile or run settings gave too.
A key the block leaves out keeps the run's value.

## What changes

- `loomengine.ApplyCodeBudget` is replaced by `ApplyCodeProfile` in the new `internal/loomengine/codeprofile.go`.
  It lays the block's `loom.code` keys over the resolved config.
  It refuses what the loom config load would refuse, naming the key's path in the block:
  an unknown key, a value of the wrong shape, a `code` area that is no mapping, a negative bounce count,
  a `review_parent_timeout_min` below 1, a model-spec that does not parse, and a fan `lenses.yaml` does not define.
  A null soft cap is laid; a null hard cap keeps the run's value.
- `withRiskBudget` in `internal/loomcli/riskbudget.go` calls it, passing the hub's config directories so fans resolve against the hub's `lenses.yaml`.
  The hard-cap-below-soft refusal and the hard-cap way forward are unchanged.
- The `template.yaml` risk comment, the `loomcli` and `runprofile` package docs, `docs/overview.md`, and the `gateslot` key comments say Code-Review settings instead of budget.
- A new `gateslot` reinterpretation, `gate-risk-profile-lays-code-settings` (`FlagRiskProfileSettings`), is registered in `internal/configreg`.
  It never rewrites `gate.yaml`.
  It flags each non-empty `gate.risk.high_profile` and `gate.risk.low_profile`,
  since a hub that named a profile for its budget now also takes the profile's models and fans.
  The flag names the way forward: drop the keys the level should not change from that profile's block, or point the key at another profile.
- The existing broad config test in `internal/loomengine/config_test.go` now covers `reviewer_model` and `reviewer_fan`.
  A test for the reinterpretation sits in `internal/gateslot/reinterpret_test.go`.
  No test per refusal of `withRiskBudget` is added.

## Design decisions

- The rank takes the profile's `loom.code` block only.
  Other modules' keys in the profile's block are not laid, since the risk level speaks for Code-Review alone.
- The Code-Review segment name and the `gateslot` risk key-name helpers (`RiskKey`, `RiskKeyName`) already exist in package `loomcli` and `gateslot`.
  This change needs no edit for them and leaves them as they are.
- `ApplyCodeProfile` validates the laid keys itself rather than leaving the check to the next config load.
  A bad profile then fails at the risk read, naming the profile key, instead of surfacing later at a reader that does not know the profile was the source.
- The reinterpretation only flags.
  A hub's profile name stays a valid choice under the wider meaning, and only the hub knows which keys the profile's block should keep.

## To check by hand

- `ApplyCodeProfile` re-implements the loom config load's checks for the keys it lays: confirm no check of the load is missing or stricter there.
- The refusals of `withRiskBudget` have no message test of their own.
- `internal/runprofile/doc.go` and `internal/loomcli/doc.go` describe the settings the rank lays; confirm no other doc still says the profile gives only the budget.

## Merge danger

The door is one-way because the change registers a config reinterpretation for `hubreconcile` to apply to `gate.yaml`.
The blast radius is `loom`: a wrong lay changes the models, fans and caps of every run whose change ranks into a profiled level.

**Door:** one-way
**Blast radius:** loom
