---
round: 1
focus:
  - "internal/farmserve/runner.go: the RunResult's ExtraToolchains is set by copying request.ExtraToolchains, not built from the extras the runner resolved through findToolchain and put on PATH. Settle whether this list really reports what the run had on PATH, as the new RunResult doc comment and docs/gate-farm.md claim, and whether any path (an early refusal or error return) sends back a result with the field left empty."
  - "internal/gatecli/farmattempt.go and farmroute.go runFarm: farmExtraToolchains is set only on the tierResult that runFarmAttempt builds. Settle whether every result that reaches failOnCarriedToolSkips (including a follow-up or budget re-run on the farm under the same lease, and any path that builds a farm tierResult some other way) carries the field, so that the carried-program check does not quietly turn off."
  - "Both cases named in the Goal: a hub with a readable package-lock.json whose listener provisioned no node, and a hub with no lock whose provisioned toolchain goes missing. Settle whether the diff closes each one end to end. On the second, check whether findToolchain on the farm refuses the run before a skip can happen, and whether the new way-forward wording ('a toolchain distribution the farm holds incomplete') matches what can really happen."
  - "Protocol bump to 13 (internal/farmwire/messages.go, doc.go, pairing_test.go): settle whether every other place that states or tests the protocol version, or lists RunResult fields (docs, version-mismatch tests, fixtures), was updated, and whether a field the caller depends on was right to be `omitempty`."
  - "internal/gatecli/farmroute_test.go TestFailOnCarriedToolSkips: the test no longer runs farmDependencies and now feeds farmExtraToolchains directly. Settle whether it still checks what its case names say, and whether any test covers the new wiring (the runner filling RunResult.ExtraToolchains, and runFarmAttempt copying it into tierResult), or the change rests on unit cases that skip the changed path."
  - "Docs and comments (docs/gate-farm.md, internal/gatecli/farmdoc.go, farmPrograms/runFarm/farmDependencies comments): settle whether the new wording matches the code. For example, the doc says a configured language counts 'only when the farm listener could read its toolchain on the hub's machine'. Check this against the comment conventions and the repository's wording rules."
  - "Commit messages: settle whether 'fix: restore the space after 'had'...' describes a real departure that needs recording, and whether the main commit's claims (a readable lock no longer fails; a provisioned toolchain whose program goes missing fails 'whatever lock the worktree holds') are borne out by the code."
---

The diff swaps the carried-toolchain signal: the old one was the dependency read in farmDependencies,
and the new one is the toolchains the farm's RunResult names.
The new field travels farmserve → farmwire → farmattempt → tierResult → farmPrograms.
Round 1 should check each hop of that path, the protocol bump, and whether the tests still exercise the real signal and not one fed in by hand.
