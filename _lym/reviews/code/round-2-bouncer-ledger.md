---
round: 2
ledger:
  - key: raddle-report-reused-slug-mixes-stores
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: cleanup-board-segment-hides-raddle-stores
    rounds: [1]
    status: resolved
  - key: prune-store-removal-failure-half-applies
    rounds: [1]
    status: resolved
  - key: raddle-store-removal-trigger-wider-than-goal
    rounds: [1, 2]
    status: open
    class: decision
    severity: LOW
    fix: mechanical
  - key: boardcli-doc-store-removal-rule
    rounds: [1]
    status: resolved
---

Round 2 re-reviewed the raddle-store-prune diff after the round-1 fixes.

Still open:

- **raddle-report-reused-slug-mixes-stores** (round 2 F1, design MEDIUM, gating):
  - The round-1 fix bounded each store's archive tags by the time window between `RaddleStoreEntry.Created` stamps.
  - That stamp is the Sketch entry's creation time, not the store's filing time.
  - A Sketch created early and raddled late therefore sorts before an older store, so `ActualUSD` and `Unlanded` can still mix runs of a reused part slug.
  - The proposed fix bounds a store by the committer time of the first-parent board commit that added its `store.json`, found during the existing history walk in `listStoredSketches`.
  - That is a new attribution source and needs a fresh review.
- **raddle-store-removal-trigger-wider-than-goal** (round 2 F2, decision LOW):
  - Arbiter ruling `arbiter-r1-cf7159` keeps the wider `offBoard` trigger.
  - The only remaining step is to record that ruling as an `Added after Discussion` entry, which is a mechanical bookkeeping step.

Resolved in round 2:

- **cleanup-board-segment-hides-raddle-stores**: the cleanup dry run now lists `raddle_stores`.
- **prune-store-removal-failure-half-applies**: `afterSave` logs a failed `RemoveAll` and then runs to the end.
- **boardcli-doc-store-removal-rule**: the docs and help state the rule `offBoard` applies.
