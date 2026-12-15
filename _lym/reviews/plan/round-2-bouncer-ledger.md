---
round: 2
ledger:
    - key: test-policy-flag-unbounded
      rounds:
        - 1
      status: resolved
    - key: probeflags-policy-mismatches-gatecli-pairings
      rounds:
        - 1
      status: resolved
    - key: peer-nested-stores-break-trim-walks
      rounds:
        - 1
      status: resolved
    - key: queue-report-leaks-other-peers-holders
      rounds:
        - 1
      status: resolved
    - key: revoke-setserving-lack-farmuser-fact
      rounds:
        - 1
      status: resolved
    - key: peer-identity-self-claimed-unbounded
      rounds:
        - 1
      status: resolved
    - key: measure-grantheads-skip-loop
      rounds:
        - 1
      status: resolved
    - key: farm-start-script-named-by-hub-only
      rounds:
        - 1
      status: resolved
    - key: farm-start-peer-cause-unreachable
      rounds:
        - 1
      status: resolved
    - key: decodepairing-fieldnames-rows-missing
      rounds:
        - 1
      status: resolved
    - key: hello-whole-pool-slots-visible
      rounds:
        - 1
      status: resolved
    - key: pairings-header-stale
      rounds:
        - 1
      status: resolved
    - key: card4-tier0-estimate-missing
      rounds:
        - 1
      status: resolved
    - key: report-peer-param-breaks-callers
      rounds:
        - 2
      status: resolved
      class: scope
      severity: BLOCKING
      fix: mechanical
---
Round 1 raised 13 findings: 8 gating `design` findings and 5 `consistency` findings. Round 2's review resolved all 13.

Round 2 raised one new finding, `report-peer-param-breaks-callers` (F14, BLOCKING, `scope`). Card 7 gives `scheduler.report` a peer parameter, and the card does not list every existing caller. The unlisted callers are `TestAnUpdateThatArrivesBrokenIsGivenUp` and `leasedSession.checkCleanedUp`. The card also does not say that existing calls pass an empty peer and read the farm unfiltered. The finding's fix text names the added targets and the empty-peer rule, and that text fixes the result, so I marked it `mechanical`.
