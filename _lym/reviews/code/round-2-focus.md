---
round: 2
focus:
  - "internal/gatecli/onetest.go (OneTestCall), internal/gatecli/run.go (runTest, runAgentRefusal) and internal/gatecli/tiers.go: for each test-runner kind, and with an empty diff, a diff that reaches no crate or test class of the named test, and a tier command with and without {targets}, does the call the gate recommends run the named test? Does any change to the run's scope also alter calls other than a run agent's one-test call on an unbilled tier3?"
  - "internal/gatecli/onetest.go (the per-kind one-test checks), internal/gatecli/tiers.go (planTierRuns), internal/langtable/counters.go and internal/gateslot/tiers.go: can an accepted call still run more than one test, through the call's own words or through the tier's command? Is a legitimate one-test call or a legitimate tier declaration now refused?"
  - "Run-facing calls and texts against what the gate refuses a run's agents on a hub with an unbilled tier3: contracts/stencils/gatefix/gatefix-body-card.md, internal/gatecli/cardtiers.go (tierTestsCall), internal/gatecli/dotnetscope.go (unrunProjectLines), contracts/specs/loom-run-calls-spec.md and the lym loom decision add help in internal/loomcli/decisioncmd.go. Does each named call pass, and does code that reads any of these lines back still parse them?"
  - "internal/boardengine/outsidesteps.go (gateCallWords) with internal/gatecli/cli.go (RefusesRunAgentCall): does the board's warning agree with the gate for calls with quoted values that hold spaces, both in code spans and in prose, without changing the judgment of other calls?"
  - "Statements about tier 3 being billed: pattern/PATTERN-gate-slot.md under Gate carry, contracts/specs/loom-plan-spec.md, and the --copies refusal in internal/gatecli/run.go (gateKeyRefusal). Does each agree with how gate.tiers.tier3.billed behaves, set to false and left out?"
---

The range under review is `git diff 6f69a7e1fd33cc1dc953943ffff0766e9159a7d5..HEAD`.
