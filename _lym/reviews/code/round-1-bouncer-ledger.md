---
round: 1
ledger:
    - key: park-lift-releases-beam-shape-parts-before-beam
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: park-lift-overrides-hand-set-draft
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: cross-machine-replay-lift-and-filing-leave-part-draft
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: filed-notice-trailing-clause-ambiguous
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 opened four keys, all against the new park-lift release of raddle-filed draft parts.

- `park-lift-releases-beam-shape-parts-before-beam` (F1): `releaseUnparkedRaddleParts` does not tell a beam-shape filing, whose parts stay draft until step 4 makes the beam, from a project-shape filing that was refused only because of a park. The suggested fix adds a store marker such as `HeldForBeam` to `RaddleStoreEntry`. That is a contract change, so it is `design-wrong`.
- `park-lift-overrides-hand-set-draft` (F2): the release picks any filed draft whose park lifts, not only parts the filing itself left draft under a park. The suggested fix records those parts, for example as `HeldUnderPark`, which raises a question about the store's done-marker contract. It is `design-wrong`.
- `cross-machine-replay-lift-and-filing-leave-part-draft` (F3): this is the author's choice between documenting the gap and running the release in the replay. It is non-gating but stays open.
- `filed-notice-trailing-clause-ambiguous` (F4): a mechanical rewording of the tail of `raddleFiledNotice`.
