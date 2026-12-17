---
round: 1
ledger:
    - key: answerer-guard-refuses-output-paths
      rounds:
        - 1
      status: resolved
      class: scope
      severity: BLOCKING
      fix: mechanical
    - key: output-paths-refusals-lack-way-forward
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: resumed-driver-gets-launch-report-path
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: prompt-path-overwritten-by-relaunch
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: webster-fork-gets-master-output-files
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: unreadable-own-record-falls-back-to-other-agent
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: orch-handoff-bullet-lacks-output-path-rule
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: lymcwd-test-header-omits-resolveinside
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 raised eight findings, all open.
The review holds that the verb, the resolver and the directive make the change the board entry asks for.
The gaps are where the directive reaches a role whose situation differs from a plain spawned agent: the read-only answerer, a resumed driver, a relaunched session, an in-session webster fork and the orch's ordered handoff.

Only the relaunch gap needs a new design element, a start prompt kept in a file that no relaunch rewrites.
The other fixes are local corrections that the finding text already spells out.
