---
round: 2
ledger:
  - key: card-none-tier-empty-on-foreign-symbol
    rounds: [1]
    status: resolved
  - key: card-symbol-target-misses-input-paths
    rounds: [1]
    status: resolved
  - key: extensionless-file-seeded-as-symbol
    rounds: [1]
    status: resolved
  - key: covers-drops-tier-of-other-tested-language
    rounds: [1]
    status: resolved
  - key: landing-narrowing-skips-other-languages
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: every-row-test-misses-own-language-case
    rounds: [1]
    status: resolved
  - key: loosened-checks-without-trailer
    rounds: [1]
    status: resolved
  - key: language-table-rule-omits-extras-read
    rounds: [1]
    status: resolved
  - key: card-form-go-tier-exception-undocumented
    rounds: [1]
    status: resolved
  - key: go-scoper-refusal-texts-stale
    rounds: [1]
    status: resolved
  - key: docs-tie-go-extras-to-hub-row
    rounds: [1]
    status: resolved
  - key: missing-root-cause-trailer
    rounds: [1]
    status: resolved
---
Round 1 raised twelve findings, one of them BLOCKING.
Round 2 reports eleven resolved and raises no new defect.

One key remains: landing narrowing.
It was filed in round 1 as an open choice and has since been ruled on: a landing is to stay as it was before the change.
Round 2 finds no commit that builds the ruling, so `diff_only`, `low_paths` and `--tier0-base` on a gate key of scope all still narrow tiers of every hub language, and can skip another language's source.
The fix changes how the narrowing chooses tiers and which path rules the derivations take, so it needs a fresh review.
