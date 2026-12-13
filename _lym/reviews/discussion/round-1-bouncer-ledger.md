---
round: 1
ledger:
    - key: guard-exemption-covers-whole-file
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: unlisted-origin-drops-local-tags
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: branch-keep-depends-on-machine-prefix
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: per-tag-dating-failure-undefined
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: pending-teardown-keep-windows
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: expired-local-copy-blocks-clone-existing-hub
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: operator-text-omits-tag-age-rule
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: multi-ref-leased-delete-fact-unpinned
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: local-drop-rule-no-tier0-home
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: tag-delete-names-wrong-lock
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: windows-command-line-bound-uncapped-round
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: gitrepo-criterion-batch-count
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: one-deleter-claim-with-no-owner
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: report-claim-ignores-local-copies
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: fabric-boundary-background-falsified-sentences
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 is the first pass over the discussion pair; all 15 findings are open.

The weight sits in three areas.
The first is the guard downgrade: the allowlist that would admit the new tag delete exempts a whole file.
The second is the rule that drops local tag copies: no rule for a failed origin read, gaps in the pending-teardown keep, a branch keep tied to a machine-local prefix, no tier-0 home, and a clone check that counts expired copies as work.
The third is the origin expiry itself: per-tag failures are undefined and the git behaviour of a multi-ref leased delete is unpinned.
The remaining findings are wording and bound corrections.
