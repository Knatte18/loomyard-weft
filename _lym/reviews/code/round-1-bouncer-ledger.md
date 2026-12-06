---
round: 1
ledger:
    - key: weaver-attempts-share-reused-strand-name
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: new-tests-stand-in-for-other-modules
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: webster-fork-after-recovery-wrong-finisher
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: summary-misstates-beam-status
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: overview-runs-strand-passage-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: earlier-master-sessions-vanish
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: non-live-session-tokens-freeze
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: master-line-nickname
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 is the first review, so no earlier ledger exists.
The gating findings are the Weaver session matching by a reused strand name, the test stand-ins, and the webster fork that finishes after a recovery.
The rest are the change description's claim about `lym beam status`, a stale passage in `docs/overview.md`, the lost earlier master sessions, the frozen tokens of a waiting session, and the nickname on the master line.
