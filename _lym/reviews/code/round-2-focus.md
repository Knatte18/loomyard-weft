---
round: 2
focus:
  - "Every path that must run tests live: `--no-carry`, `--copies`, a `carry: false` tier, hardening (`hardenLiveArgs` in internal/loomcli/hardenwiring.go), guard steps and any run that must start its tests. Does each reach `go test` with the result cache off when the tier sets `gate.tiers.<tier>.test_cache`? Check `TierEnv` in internal/gateslot/pool.go and its callers in internal/gatecli."
  - "A `lym gate test` started inside a slot holder's child, such as a card's Verify line (internal/cardverify/runner.go) or a drift step (internal/driftengine/steprun.go), inherits GOFLAGS from `HolderEnv`. Which `-count` or `-skip` flag takes effect for a caching tier there, and do the `TierEnv` doc comment and internal/gatecli/doc.go describe that behaviour correctly?"
  - "New or changed comments and docs in internal/gateslot and internal/gatecli: is every config key named in full, as `PATTERN-config-key-names` requires?"
  - "Does a test drive a caching tier through `lym gate test` and check the GOFLAGS its command receives, with the run's own tier number and tier settings, against an independently written expected value?"
---
