---
round: 2
ledger:
    - key: lym-child-end-not-logged
      rounds: [1]
      status: resolved
    - key: record-write-cannot-replace-undecodable
      rounds: [1]
      status: resolved
    - key: sweep-reruns-lasting-refusal
      rounds: [1]
      status: resolved
    - key: lym-child-no-time-bound
      rounds: [1]
      status: resolved
    - key: record-write-failure-stop-untested
      rounds: [1]
      status: resolved
    - key: unlisted-non-prime-non-beam-refusal
      rounds: [1, 2]
      status: open
      class: decision
      severity: LOW
      fix: design-wrong
    - key: refused-line-contradictory-asks
      rounds: [1]
      status: resolved
    - key: duplicate-slugs-accepted
      rounds: [1]
      status: resolved
    - key: stencil-header-names-removed-function
      rounds: [1]
      status: resolved
    - key: relay-comments-say-fingerprint
      rounds: [1]
      status: resolved
    - key: summary-blast-radius-narrow
      rounds: [1]
      status: resolved
    - key: summary-overstates-sweep-refusal
      rounds: [1]
      status: resolved
    - key: redundant-second-start-subtest
      rounds: [1]
      status: resolved
    - key: comments-name-old-triagereleases
      rounds: [1]
      status: resolved
    - key: no-note-way-forward-omits-channel
      rounds: [1]
      status: resolved
---
Round 1 raised 15 findings. Round 2 resolved 14 of them. The one left is the refusal of a worktree that is neither the prime nor a beam. The parent holds it, and it stays open until an added entry settles it.
