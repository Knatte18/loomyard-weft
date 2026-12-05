---
round: 1
focus:
  - "internal/areaengine/config.go and internal/hubgeom/areaboot.go: does the switch read follow no symbolic link, and fail closed or open correctly when the board config is missing, unreadable or malformed?"
  - "Area-on predicate (area file exists AND area.enabled on, plus 'an area that runs stays an area hub until it stops'): is it applied the same way in the guard, the area verbs, hubregistry and reed's server boot, with no caller still testing the area file alone?"
  - "Boot of a hub with the switch on and no area file, and `lym area init` refusing a hub that already has an area file: do the refusals name `lym area init` as claimed, and does any path strand a hub that cannot start or cannot be initialised?"
  - "internal/configreg, internal/configcli/hubwide.go: does `lym config` show and set `area.enabled` like any hub key, default off, and does a write say the change takes effect at the hub's next start?"
  - "Move of the no-link opener from slackengine to areaengine (regularbeneath.go): is no caller or reference to the old location left, and is behaviour unchanged for slackcli and slackengine?"
  - "Tests changed in inside_test.go, area_test.go, cli_test.go, hubregistry/area_test.go and areahubrefusal_integration_test.go: is any assertion widened or removed without a Loosened-Check trailer, and does any new test duplicate an existing one?"
  - "docs/overview.md and doc comments in areacli, areaengine and hubgeom: do they match the new behaviour and avoid naming the tooling that wrote the change; does _lym/landing/summary.md, including Merge danger door and blast radius, match the diff?"
---

Seed focus for round 1. The record holds only the board entry under `## Goal`, so the answer key is that entry alone.
