---
round: 1
ledger:
  - key: failed-refusal-post-warns-every-tick
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: listing-test-misses-shared-refusal-episode
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: summary-overstates-listing-cadence
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised three findings, all new.

- `failed-refusal-post-warns-every-tick` (gating): the run listing now reads each listed run's value on scheduling ticks,
  so a refusal that cannot be posted warns on every tick instead of once per episode of failures.
  The post retry is correct and stays.
- `listing-test-misses-shared-refusal-episode`: the listing test lists once, so nothing pins that repeated listings and stamped mails share one refusal episode.
- `summary-overstates-listing-cadence`: the change description says the listing runs on every tick; it runs on scheduling ticks and heartbeats.
