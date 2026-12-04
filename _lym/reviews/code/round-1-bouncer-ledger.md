---
round: 1
ledger:
  - key: farm-dependency-fetch-not-once-per-package
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: package-measurement-does-not-show-cut
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: mechanical
  - key: farmrig-field-docs-name-only-startfarm
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised three findings, none of them `design` or BLOCKING.

- `farm-dependency-fetch-not-once-per-package` (F1): tests that keep their own farm still pay the toolchain send and cold build.
  The parent chooses between accepting the gap with a board note and building a store shared between farm servers.
- `package-measurement-does-not-show-cut` (F2): the package time rose from 645.3 s to 664.5 s, and the summary shows no figure for the causes it names.
  The parent chooses between accepting the figures and using the one allowed repeat measurement.
- `farmrig-field-docs-name-only-startfarm` (F3): the `farmRig` field docs and the `reconnect` doc name an outdated writer of `server` and `port`.
