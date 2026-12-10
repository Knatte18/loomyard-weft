---
round: 2
focus:
  - "internal/shuttlecli/smoke_cachettl_test.go, TestSmokeRoleCacheLifetimeBeatsLowerSettingsLayers: the test writes 5m for both prompt-cache TTL variables into hub.prime/.claude/settings.json and asserts every transcript request asks for 1h, while the webster pane launch line (buildLaunchCmd in command.go, sh.WithEnv(promptCacheTTLEnvKey, ...)) also exports 1h. Settle whether the test now carries a control proving the project settings layer was actually applied in the forged hub, so the test would fail on the code before this change, and whether that control's assertion is sound."
  - "internal/shuttleengine/claudeengine/doc.go, the package doc's lines about an engine told no board directory and an opened session outside a hub: settle whether they agree with writeStandaloneOpenSettings and OpenLaunch, which always write the prompt-cache TTL env block and add the status line only when the lym binary resolves."
---

Both entries follow the round-1 findings: the first is the one gating gap, the second a
doc drift whose fix should be confirmed to have landed consistently.
