---
round: 1
focus:
  - "internal/gatecli/scope.go: does every code path that reads a gate key's Scope (not only withGateScope and computeScope) treat scope own like diff where it must, for example diffBaseGroups, whole-tier handling, the inert-path narrowing and the --diff, --base and explicit-target forms? Grep for scopeDiff and the literal \"diff\" across internal/gatecli and internal/gateslot."
  - "Guard step under scope own: DeriveChangedTargets says Guards holds the guard tests of every package outside the changed ones. The Change section says the guard step keeps running as it does now. Does targetsFor with changedOnly build Guards and Watched the same way as the impacted-set path, and do the guard tests of the dependents still run?"
  - "internal/impactset: do the fallbacks to Whole (go.mod, go.sum, unmapped paths, the cmd/lym main package) behave the same under changedOnly as under the impacted set, and does the doc comment on DeriveChangedTargets state what the code does?"
  - "internal/gateslot/reinterpret.go MoveWriterKeysToOwnScope: is the YAML rewrite safe for comments, ordering and a hub entry with other fields, is it idempotent, and is it registered with the right ID and order in configreg? Does a gate.yaml with tiers tuned on the key keep them?"
  - "Hub gate.yaml and documented defaults: the Change section requires the hub's gate.yaml and its documented defaults to change. Check template.yaml, gateslot doc.go, gatecli doc.go, impactset doc.go, the pattern/PATTERN-test-speed.md table and any spec or help text that lists gate scopes, for a remaining mention that omits own or still calls the two keys scope diff."
  - "Scope against the Goal entry: internal/gatecli/cli.go changes the help sentence about the detached runner's printing ('once the run ended' to 'then prints the result'). Does the entry license that change? Also check the loomcli test edits (landingdeps_verify_test.go, wiring_darn_test.go) and the config_test.go edits for loosened assertions."
  - "Test economy and coverage: do scopes_integration_test.go, targets_test.go and reinterpret_test.go assert independent literal expectations, cover the new own behavior (including the stderr line and the guard step), and avoid duplicating each other?"
---

Seeded from the decision record's Goal entry and the diff over the review range.
