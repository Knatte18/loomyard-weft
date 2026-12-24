---
round: 1
ledger:
    - key: full-ref-name-never-attributed
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: checked-out-branch-dropped-before-attribution
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: subagent-fork-opens-mark-before-self-check
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: scratch-dir-name-repeated-literal
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: ref-written-through-variable-or-mirror-only-warns
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: one-failed-read-discards-whole-mark
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: push-behind-wrapper-or-shell-silent
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: heredoc-text-push-halts-round
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: any-scratch-path-counts-as-throwaway-repo
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: first-violation-hides-push-or-ref-change
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: probed-and-resumed-tables-lack-fork-target
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: warnings-dropped-unless-round-accepted
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: design-wrong
    - key: cd-leaks-out-of-parenthesized-group
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: package-doc-overstates-push-check
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: lens-reports-counted-as-fork-changes
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: unknown-placement-stash-charged-to-fork
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: stale-parent-bash-commands-comment
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 reviewed the change that replaces reading shell text with a comparison of the target.
It raised 17 findings: 4 BLOCKING, 6 MEDIUM and 7 LOW. All are open.

The findings group into four areas:

- Attribution of shared ref changes to fork commands.
- The fork-target mark: when it opens, what it holds and which tables carry it.
- The push check's reading of commands and placement of repositories.
- What the verdict, the warnings and the docs report.

The reviewer ran the tier0 tests of the changed packages only; the real-git tests of `gitmark` and `forktarget.go` were not run.
