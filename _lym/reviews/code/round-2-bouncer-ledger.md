---
round: 2
ledger:
    - key: records-branch-named-after-author-branch
      rounds:
        - 1
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: prreview-tests-hand-write-github
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: branch-exists-refusal-wrong-remedy
      rounds:
        - 1
      status: resolved
    - key: dobby-orphans-review-pair-untested
      rounds:
        - 1
      status: resolved
    - key: record-pair-keep-untested
      rounds:
        - 1
      status: resolved
    - key: pattern-pair-remote-orphan-definition
      rounds:
        - 1
      status: resolved
    - key: shuttle-open-child-exit-not-logged
      rounds:
        - 1
      status: resolved
    - key: stale-review-entry-keeps-github-reads
      rounds:
        - 1
      status: resolved
    - key: sequential-github-reads-stall-probe
      rounds:
        - 1
      status: resolved
    - key: fabricengine-doc-omits-originbranch
      rounds:
        - 1
      status: resolved
    - key: dobbyengine-doc-old-orphan-definition
      rounds:
        - 1
      status: resolved
    - key: blast-radius-names-less-than-diff
      rounds:
        - 1
      status: resolved
    - key: duplicate-leftover-row
      rounds:
        - 1
      status: resolved
    - key: stat-failure-read-as-standing-pair
      rounds:
        - 1
      status: resolved
    - key: orphan-notice-window-before-record
      rounds:
        - 1
      status: resolved
---
Round 1 raised fifteen findings, two of them BLOCKING design.
Round 2 resolves thirteen and keeps the two BLOCKING ones open.

The records-branch finding remains: the review pair's records branch is still the author's `<head>-weft`, and every removal pushes it.
The test stand-in finding remains: GitHub's answers are still hand-written in prreview's tests, and the fix round added a third stand-in in battencli.
Both fixes change a design, so each is marked `design-wrong`.
