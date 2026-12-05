---
round: 1
ledger:
  - key: codex-compaction-fires-at-cap
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: overview-shuttle-section-omits-launch-cap
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: claude-cap-test-duplicates-advisor-test
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised three findings.
F1 (`codex-compaction-fires-at-cap`) is the gating one: Codex's `model_auto_compact_token_limit` is the count at which compaction fires, so passing the cap through unchanged lets a Codex piecer reach 100k.
F2 (`overview-shuttle-section-omits-launch-cap`) asks the shuttle section of `docs/overview.md` to document the launch cap and each engine's realization of it.
F3 (`claude-cap-test-duplicates-advisor-test`) asks to fold the new Claude cap test into the advisor settings test.
