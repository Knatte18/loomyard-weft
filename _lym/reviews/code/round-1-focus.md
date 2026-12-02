---
round: 1
focus:
  - "internal/farmserve/update.go: does every update refusal now name a way forward that resends the update, with none left telling the caller to restart from the shortcut?"
  - "internal/farmserve/update.go: is the refused-build record keyed per build and bounded, and does the refusal a caller meets name that caller's own build, including when a second build is refused?"
  - "internal/gateslot/config.go and internal/gatecli/farmroute.go, farmchoice.go, farmattempt.go: is gate.farm.tier_parallel keyed to the farm machine and read for the farm the tier run holds, so another farm never inherits its counts?"
  - "internal/gateslot/keynames.go, template.yaml and docs/gate-farm.md: do the key name, template and docs agree on the new key shape, and does a config in the old tier-only shape fail or migrate cleanly?"
  - "internal/farmserve/update_test.go and internal/gateslot/config_test.go: do the new and changed tests guard the bugs fixed without duplicating coverage, and is any pre-existing assertion loosened?"
  - "Commit messages and _lym/landing/summary.md: do the Root-Cause trailers name the defect the diff removes, and does the Merge danger door and blast radius match the config-key change?"
---

Seed focus from the decision record's three items: update refusals, the refused-build record, and per-farm tier parallelism.
