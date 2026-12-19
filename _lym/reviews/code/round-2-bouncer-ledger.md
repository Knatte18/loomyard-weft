---
round: 2
ledger:
    - key: crashreport-test-runs-in-task-gates
      rounds:
        - 1
        - 2
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: tier5-contradicts-tier-rule-text
      rounds:
        - 1
      status: resolved
    - key: watch-paths-narrowing-rule-untested
      rounds:
        - 1
      status: resolved
    - key: no-carry-untouched-tier-says-runs-none
      rounds:
        - 1
      status: resolved
    - key: deploy-docs-say-release-always-signed
      rounds:
        - 1
      status: resolved
    - key: deploy-way-forward-wrong-without-release-key
      rounds:
        - 1
      status: resolved
    - key: proposed-tier5-config-drops-env
      rounds:
        - 1
      status: resolved
    - key: watch-paths-warning-says-ranked
      rounds:
        - 1
      status: resolved
    - key: deploy-way-forward-key-name-not-full
      rounds:
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
---
Round 1 opened eight keys. Round 2 found seven of them resolved, including the only gating one, the untested `watch_paths` narrowing rule.

`crashreport-test-runs-in-task-gates` stays open. An arbiter ruling of 2026-12-19 keeps the .NET test in `tier5` with no marker and fixes the wording to use. The review found that wording not yet applied in `pattern/PATTERN-test-speed.md` or `_lym/landing/summary.md`.

Round 2 added one key, `deploy-way-forward-key-name-not-full`. The new deploy way-forward text spells the release gate key by hand and not in full.
