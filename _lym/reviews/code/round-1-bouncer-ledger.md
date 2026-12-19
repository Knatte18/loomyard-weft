---
round: 1
ledger:
    - key: done-when-git-calls-not-halved
      rounds:
        - 1
      status: open
      class: decision
      severity: BLOCKING
      fix: design-wrong
    - key: repeated-literals-with-named-constant
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: inprocess-gate-admits-sha256-and-git-env
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: refat-folds-every-git-error-to-absent
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: summary-figures-and-checks-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: summary-lacks-per-subcommand-listing
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: reads-kept-on-git-without-reason
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: design-wrong
    - key: write-sequence-not-batched
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: design-wrong
    - key: client-boundary-background-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: walk-limit-handoff-untested
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: linked-worktree-per-worktree-refs-missing
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: branch-in-several-worktrees-names-other-path
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: commitof-resolves-refused-names-ignores-replace
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: upstream-without-fetch-refspec-answers-in-process
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: gogit-test-comment-stale-reason
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 is the first round; no earlier ledger exists. All 15 findings of the review are open, one key each, with no relabel.

Three themes:

- **Target and scope of the board entry:** the call-count bar, the per-subcommand listing, reasons for reads left on git, and write batching.
- **Parity of in-process reads with git:** the gate's admission conditions, linked-worktree refs, multi-worktree checkouts, revision resolution, and an upstream with no fetch refspec.
- **Tests and text:** the loosened `refAt` helper, the untested walk limit, repeated literals, and stale description, rule background and test comment.

The call-count bar needs a decision from the run's parent.
