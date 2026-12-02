---
round: 2
focus:
  - "internal/shuttleparity/seats_test.go, newParityFixture: does the gate layer's refuse_raw list reach the board's gate.yaml through the gate module's own writer (configengine.Set over gateslot.ConfigSpec()) rather than an edit of gateslot.ConfigTemplate() text, and does TestSeats_CodexManifestHoldsClaudes still fail once the refuse row is dropped from either engine's manifest?"
  - "internal/shuttlecli/manifest_test.go, TestManifestEngines_CodexPrepareRunsNoHookOrProbe: are the codex.yaml base and local layers and the claude.yaml layer written through configengine.Set over each engine module's ConfigSpec() rather than YAML literals, and does the test's doc comment claim only what its assertions prove about the hook and the sandbox probe?"
  - "internal/shuttleparity/seats_test.go, TestSeats_CodexManifestHoldsClaudes and refuseRawRowNames: can the refuse-row loop run over an empty name set and pass without checking anything?"
---

The focus checks the places where the round-1 fixes landed.
