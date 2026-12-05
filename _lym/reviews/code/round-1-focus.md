---
round: 1
focus:
  - "internal/loomcli/preflightgate.go: does `preflightGate` pass an absent gate.yaml and a zero-tier hub, refuse only declared tiers without tier0, and load the same config layers `lym gate test` loads (`fabricengine.ConfigDirs(location)` evaluated at wire time against the lookup `gateslot.LoadConfig` callers use)?"
  - "internal/gateslot/tiers.go: does `RequireTier0` check the same key (`tierKey(0)`) as the refusal in `internal/gatecli/tiers.go` `planTierRuns`, and does `Config.Gate` keep its old behavior for a zero-tier hub and for a listed undeclared tier?"
  - "internal/gatecli/tiers.go `noTier0Refusal`: against the decision record's added entry, does the text name `gate.tiers.tier0`, the set command, and tell a non-prime agent to report status FAILED naming the key to its parent and never run tests another way; is `Tier0SetCommand` a valid `lym config gate --set` form?"
  - "internal/preflightshed/preflight.go: is the gate check placed in the check order and wired through `Env.PreflightGate` for every loom recipe, so no recipe's Preflight row skips it; does a nil check stay inert?"
  - "Scope against the decision record: the diff must not refuse zero-tier hubs or change their fixtures; check the diff for any such change, and for the `wiring.go` drift-closure rewrite that the record does not ask for."
  - "Tests (test economy): in `internal/gateslot/config_test.go`, `internal/loomcli/wiring_test.go`, `internal/preflightshed/preflight_test.go`, `internal/gatecli/tiers_test.go` and `test_integration_test.go`, do any new tests duplicate one another's coverage, or any changed assertion loosen a test that exists at the base?"
  - "Commit trailers: does the `Root-Cause:` trailer on 7ddec373b name a defect the diff removes, and are the doc comments in `internal/gatecli/doc.go`, `internal/gateslot/doc.go` and `internal/preflightshed/doc.go` free of tooling names and consistent with the code?"
---

Seed focus drawn from the record's added entry (narrow refusal: tiers declared but no tier0; zero-tier hubs unchanged;
reworded `lym gate test` refusal) and the committed diff.
