---
round: 1
ledger:
  - key: test-policy-flag-unbounded
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: probeflags-policy-mismatches-gatecli-pairings
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: peer-nested-stores-break-trim-walks
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: queue-report-leaks-other-peers-holders
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: revoke-setserving-lack-farmuser-fact
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: peer-identity-self-claimed-unbounded
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: measure-grantheads-skip-loop
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: farm-start-script-named-by-hub-only
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: farm-start-peer-cause-unreachable
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: decodepairing-fieldnames-rows-missing
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: hello-whole-pool-slots-visible
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: pairings-header-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: card4-tier0-estimate-missing
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first review, so there is no earlier ledger. It raised 13 findings.

Gating design findings (8):
- F1 (`test-policy-flag-unbounded`): the `-test-policy` flags need to be tied to `-test-root`.
- F2 (`probeflags-policy-mismatches-gatecli-pairings`): the tier1 policy has to match what gatecli sends, and `checkServable` has to move to card 9 or the cards have to land in one batch.
- F3 (`peer-nested-stores-break-trim-walks`): the trim walks for the nested stores have to be added.
- F4 (`queue-report-leaks-other-peers-holders`): the queue report has to show only this peer's holders and queued runs.
- F5 (`revoke-setserving-lack-farmuser-fact`): `Revoke` and `SetServing` have to take the farm-user fact.
- F6 (`peer-identity-self-claimed-unbounded`): card 7 has to state the bound on the self-claimed peer name.
- F7 (`measure-grantheads-skip-loop`): `measure` and `grantHeads` have to pick the same request.
- F8 (`farm-start-script-named-by-hub-only`): the start script and log need a per-peer name.

Non-gating consistency findings (5): F9 to F13.
