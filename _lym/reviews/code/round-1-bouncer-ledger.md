---
round: 1
ledger:
    - key: start-ignores-standing-adopt-hold
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: hub-pause-holds-runner-in-pull-with-locks
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: claim-between-observe-reads-settles-live-run-failed
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: settling-skipped-off-the-scheduling-path
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: anchor-change-ends-waiting-runner
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: daemon-wakeups-names-old-land-lock-file
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: comments-give-land-lock-to-landings-alone
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: prune-help-omits-kept-done-actions
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: lym-files-cache-list-omits-action-runs
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: prime-wait-bound-comment-names-two-uses
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 is the first round, so no key is carried forward or recurring.

The open gating work sits in the start and settle path of the action step (adopt hold, settling on every tick, the two-read race in `observe`) and in the runner's lifetime (a pause during the pull, an anchor change while it waits for a lock).
The remaining keys are stale or incomplete comments, help text and PATTERN background lists.

The review states two things as unverified in its fixes: that the error of the pause gate's `Sleep` ends every fetch of the pull, and how the pass harness keeps a catch-up owed through a tick.
F1 to F5 were found by reading the code, not by reproducing them.
