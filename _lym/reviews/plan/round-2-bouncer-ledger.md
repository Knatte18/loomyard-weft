---
round: 2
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
      status: open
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
---
Round 1 raised 17 findings. Round 2 found 14 of those keys resolved and three still open, and raised three new ones. All six open keys are BLOCKING.

The persisting group is the reach of the host-side runs.
Each of the two confinement keys had its named sites closed, then showed further sites of the same kind: the merge guard's records fetch writing `FETCH_HEAD`; and, in the reset, the code fetch, the go-git reads of HEAD, and the records push and commit.
This is an enumeration gap in method: cards list sites one at a time, with no walk of every git call and file open a host run reaches.
The reset's records push still takes its branch from a HEAD the tent writes; only the code side was closed.

The new keys are the reset's refusals placed in the engine against `PATTERN-fabric-core`, a `tier0` test over a `gitkit` worktree against `PATTERN-test-speed`, and an end-to-end test whose tented shell sets no code-store variable.

The reviewer's D7 choice for the records push and commit (confine them, or record an exception) may need the parent's ruling.
