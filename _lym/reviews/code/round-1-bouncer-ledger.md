---
round: 1
ledger:
  - key: cachettl-smoke-no-lower-layer-control
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: claudeengine-doc-open-settings-status-line-only
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
---

Round 1 is the first round, so nothing carries forward from an earlier ledger.

- `cachettl-smoke-no-lower-layer-control` (F1): the live smoke test
  TestSmokeRoleCacheLifetimeBeatsLowerSettingsLayers has no control showing the project
  settings `5m` layer was in effect, so it cannot tell new code from old. The fix changes what
  the test proves and how (a probe env var read back through the agent), and the finding
  marks a part of it unverified, so the new text needs a fresh review: design-wrong.
- `claudeengine-doc-open-settings-status-line-only` (F2): two lines of the claudeengine
  package doc (doc.go:540, doc.go:564) still say the outside-hub open settings hold only the
  status line, while writeStandaloneOpenSettings now always writes the TTL env. The finding
  gives the replacement wording: mechanical.
