---
round: 2
ledger:
    - key: destructive-guard-skips-allowlisted-files
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: guard-exemption-covers-whole-file
      rounds:
        - 1
      status: resolved
    - key: unlisted-origin-drops-local-tags
      rounds:
        - 1
      status: resolved
    - key: branch-keep-depends-on-machine-prefix
      rounds:
        - 1
      status: resolved
    - key: per-tag-dating-failure-undefined
      rounds:
        - 1
      status: resolved
    - key: pending-teardown-keep-windows
      rounds:
        - 1
      status: resolved
    - key: expired-local-copy-blocks-clone-existing-hub
      rounds:
        - 1
      status: resolved
    - key: operator-text-omits-tag-age-rule
      rounds:
        - 1
      status: resolved
    - key: multi-ref-leased-delete-fact-unpinned
      rounds:
        - 1
      status: resolved
    - key: local-drop-rule-no-tier0-home
      rounds:
        - 1
      status: resolved
    - key: tag-delete-names-wrong-lock
      rounds:
        - 1
      status: resolved
    - key: windows-command-line-bound-uncapped-round
      rounds:
        - 1
      status: resolved
    - key: gitrepo-criterion-batch-count
      rounds:
        - 1
      status: resolved
    - key: one-deleter-claim-with-no-owner
      rounds:
        - 1
      status: resolved
    - key: report-claim-ignores-local-copies
      rounds:
        - 1
      status: resolved
    - key: fabric-boundary-background-falsified-sentences
      rounds:
        - 1
      status: resolved
---
Round 1 raised 15 findings, around three areas: the guard downgrade for the new tag delete, the rule that drops local tag copies, and the origin expiry's per-tag failures and git behaviour.
Round 2 reports all of them resolved.
The review reproduced the leased multi-ref delete behaviour with git 2.53.0 and accepted the fixer's wider branch keep and local-copy condition.

Round 2 raises one finding, on text the round 1 fix changed.
`housekeeping.go` now has a token-scoped exemption, but the guard test returns early for every whole-file allowlisted file before it checks banned tokens.
Those files may therefore call the new origin delete unguarded, against the bound the record states in its rationale, its guard criterion and its proposed `PATTERN-fabric-boundary` Review bullet.
