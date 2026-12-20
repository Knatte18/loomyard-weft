---
round: 1
ledger:
  - key: lasting-absent-store-still-waits-on-lock
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: lockfree-read-keeps-mid-replay-store
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: bolt-lock-holder-not-addressed
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: override-share-of-whole-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised four findings, all open.

- `lasting-absent-store-still-waits-on-lock` (F1): `Renderer.read` refuses on a held lock in two lasting hub states, no `heddle.json` and overrides on with no override file.
- `lockfree-read-keeps-mid-replay-store` (F2): a whole lock-free read can see a Bolt pull's mid-replay checkout, or drop the override layer while `heddle.yaml` is mid-rewrite.
- `bolt-lock-holder-not-addressed` (F3): the goal's point of finding the lock holder is neither built nor recorded as dropped.
- `override-share-of-whole-untested` (F4): no test drives the override file's term in `readLayers` with `lym_override` on.
