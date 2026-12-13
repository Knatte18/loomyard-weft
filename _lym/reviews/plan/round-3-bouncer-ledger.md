---
round: 3
ledger:
    - key: host-merge-records-writes-follow-symlinks
      rounds:
        - 1
        - 2
      status: resolved
      class: scope
      severity: BLOCKING
      fix: design-wrong
    - key: host-reset-unconfined-git-and-file-opens
      rounds:
        - 1
        - 2
        - 3
      status: resolved
      class: scope
      severity: BLOCKING
      fix: design-wrong
    - key: reset-records-push-pushes-head-branch
      rounds:
        - 1
        - 2
      status: resolved
      class: scope
      severity: BLOCKING
      fix: design-wrong
    - key: tenterkit-breaks-testkit-import-rule
      rounds:
        - 1
      status: resolved
    - key: wrapped-run-skips-tenter-freeze
      rounds:
        - 1
      status: resolved
    - key: gated-start-joins-other-step-or-batch
      rounds:
        - 1
      status: resolved
    - key: recorded-merge-gone-host-answers-missing
      rounds:
        - 1
      status: resolved
    - key: host-read-heads-stale-own-tip
      rounds:
        - 1
      status: resolved
    - key: merged-field-has-no-producer
      rounds:
        - 1
      status: resolved
    - key: shared-decisions-depart-from-record
      rounds:
        - 1
      status: resolved
    - key: card-11-missing-after-card-5
      rounds:
        - 1
      status: resolved
    - key: cards-7-10-pattern-md-unordered
      rounds:
        - 1
      status: resolved
    - key: role-benches-tented-fabric-add
      rounds:
        - 1
      status: resolved
    - key: stage-pathspecs-not-literal
      rounds:
        - 1
      status: resolved
    - key: empty-tenter-refusal-unreachable
      rounds:
        - 1
      status: resolved
    - key: host-conclude-message-source-unstated
      rounds:
        - 1
      status: resolved
    - key: admitted-verbs-write-free-search-unnamed
      rounds:
        - 1
      status: resolved
    - key: host-reset-refusals-outside-fabriccore
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: tier0-test-planned-over-gitkit-worktree
      rounds:
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: tented-e2e-runs-verbs-in-process
      rounds:
        - 2
      status: resolved
      class: scope
      severity: BLOCKING
      fix: mechanical
    - key: reset-leased-push-deadlocks-on-own-locks
      rounds:
        - 3
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: common-dir-handle-resolves-no-common-dir
      rounds:
        - 3
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: reset-fetch-updates-refs-from-task-worktree
      rounds:
        - 3
      status: resolved
      class: scope
      severity: BLOCKING
      fix: design-wrong
    - key: host-merge-rules-decided-in-engine
      rounds:
        - 3
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: lock-test-placed-in-fabricengine
      rounds:
        - 3
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
---
Round 1 raised 17 findings and round 2 raised six, all six BLOCKING.
Round 3 reports five of those six resolved and one still open, and raises five new ones.
All six open keys are BLOCKING.

The persisting key is the reach of the host-side runs, open since round 1.
Its earlier named sites were closed one group at a time.
What holds it open now is the added decision that host git writes no reflog and follows no planted link: no card turns reflogs off, one card still writes and tests a reflog entry, and another still accepts appends through a planted link.
The fix leaves the parent a choice between recording the remaining writes as bounds in D7 and confining them too.

The new keys are the reset's leased push re-taking locks its caller holds, a common-dir handle that cannot resolve its own common dir (brought in by moving the fetch onto it), the reset's origin fetch still run from the task worktree, merge rules decided in `fabricengine` against `PATTERN-fabric-core`, and a lock test placed outside the lock module's package.
The reset fetch was named as a site of the persisting key in round 2.

Confinement is still being closed site by site.
A walk of every git call, ref update, lock and file open a host run reaches would end it sooner.
