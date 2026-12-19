---
round: 2
ledger:
    - key: done-when-git-calls-not-halved
      rounds: [1, 2]
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: repeated-literals-with-named-constant
      rounds: [1]
      status: resolved
    - key: inprocess-gate-admits-sha256-and-git-env
      rounds: [1]
      status: resolved
    - key: refat-folds-every-git-error-to-absent
      rounds: [1, 2]
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: summary-figures-and-checks-stale
      rounds: [1, 2]
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: summary-lacks-per-subcommand-listing
      rounds: [1]
      status: resolved
    - key: reads-kept-on-git-without-reason
      rounds: [1]
      status: resolved
    - key: write-sequence-not-batched
      rounds: [1]
      status: resolved
    - key: client-boundary-background-stale
      rounds: [1]
      status: resolved
    - key: walk-limit-handoff-untested
      rounds: [1]
      status: resolved
    - key: linked-worktree-per-worktree-refs-missing
      rounds: [1]
      status: resolved
    - key: branch-in-several-worktrees-names-other-path
      rounds: [1]
      status: resolved
    - key: commitof-resolves-refused-names-ignores-replace
      rounds: [1]
      status: resolved
    - key: upstream-without-fetch-refspec-answers-in-process
      rounds: [1]
      status: resolved
    - key: gogit-test-comment-stale-reason
      rounds: [1]
      status: resolved
---
Round 1 opened 15 keys. Round 2 resolved 12 of them and raised no new key.

Three remain open:

- **Call-count bar:** the latest tier1 row is 5,404 against a bar of 4,209. The parent's ruling accepts about 5,400, but no added entry settles the held finding. The reviewer lowered it from BLOCKING to MEDIUM.
- **Loosened test helper:** `refAt` now fails on real git errors, but `tip` and `commitFileAt` still accept an absent ref.
- **Change description figures:** the before figures are tier2 baselines labelled tier1, and the fabricengine after figure names no run a reader can check.

Not raised as findings in round 2, and so not ledger keys: nested-tag peeling, a shallow history with its parents present, `GIT_ICASE_PATHSPECS`, a doc.go paragraph placement, and the name `refGlobCharacters`.
