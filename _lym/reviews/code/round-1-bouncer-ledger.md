---
round: 1
ledger:
    - key: records-pull-refuses-branch-ahead-of-upstream
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: hub-pull-board-side-reads-as-up-to-date
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: bolt-push-retry-replay-realign-in-process
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: design-wrong
    - key: records-pull-refusals-and-undo-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: every-readtreemove-failure-reads-as-overwrite
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: blast-radius-names-only-board
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 (first round, no prior ledger). Six findings are open. The BLOCKING one is that the host records pull refuses a records branch ahead of its upstream, where the in-process `git pull --ff-only` succeeds. Two further design findings are the hub pull reporting a routed board pull as up to date, and no test of the records pull's refusals or undo. F3 (the tented Bolt.Push retry still replays and realigns in process) is a scope finding whose fix needs the author to choose between routing and documenting; it is marked design-wrong for that reason. The remaining two LOW findings are a misleading overwrite error and a blast radius that names only the board.
