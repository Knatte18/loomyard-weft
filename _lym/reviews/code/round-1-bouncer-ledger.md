---
round: 1
ledger:
  - key: farm-server-unit-resolution-before-hub-gate
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: gate-farm-doc-old-start-condition
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: other-paths-start-own-user-server-without-hub
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: peer-start-outside-unit-message-takeover
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1, the first round, found that the diff makes the change the Goal asks for.
Four findings are open, none of them gating.

- `farm-server-unit-resolution-before-hub-gate` (F1): a failure to resolve the units or the state directory can still show a failed `farm_server` on a machine that serves no peer's hub.
- `gate-farm-doc-old-start-condition` (F2): `docs/gate-farm.md` does not state the accepted-hub condition.
- `other-paths-start-own-user-server-without-hub` (F3): `lym peer start` and the boot unit still start the server without an accepted hub. This lies outside the Goal, and the run's parent decides it.
- `peer-start-outside-unit-message-takeover` (F4): the outside-unit message promises a takeover at `lym machine start` that may not happen.
