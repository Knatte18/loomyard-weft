---
round: 1
ledger:
  - key: test-cache-key-named-bare-in-comments
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: mechanical
  - key: live-runs-replay-cached-results
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: inherited-count-flag-disables-test-cache
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: tier-cache-flag-wiring-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 is the first round, so every key is new.

- `test-cache-key-named-bare-in-comments`: new comments name `test_cache` without its full dotted path.
- `live-runs-replay-cached-results`: `--no-carry` and `--copies` runs of a caching tier can report green without starting a test binary.
- `inherited-count-flag-disables-test-cache`: a gate run under a slot holder inherits `-count=1`, which overrides the tier's caching;
  the review leaves open whether to document that or to change it.
- `tier-cache-flag-wiring-untested`: no test checks the GOFLAGS a caching tier's command receives through `lym gate test`.
