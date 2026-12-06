---
round: 2
focus:
  - "Does any test pass through the hub refusal check and the shortcut's exempt-argv check with the area-hub condition set, by running `lym s` from a host shell over a booted area? Look in cmd/lym/areahubrefusal_integration_test.go and internal/areacli/area_test.go, and settle whether a break in that wiring would fail a test."
  - "In internal/areaengine/env_test.go, does the environment test still pin that the agent socket comes from the roots and replaces the host's SSH_AUTH_SOCK, after any merge of its subtests?"
---

Focus targets the tests added for the shortcut exemption and the agent socket.
