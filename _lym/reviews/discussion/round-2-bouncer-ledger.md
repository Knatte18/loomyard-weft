---
round: 2
ledger:
    - key: d5-handback-park-vs-declared-wait
      rounds:
        - 1
      status: resolved
    - key: d9-precedence-silences-severe-stalls
      rounds:
        - 1
      status: resolved
    - key: d13-comment-author-bypasses-trust-check
      rounds:
        - 1
      status: resolved
    - key: d9-covered-marker-not-persisted
      rounds:
        - 1
      status: resolved
    - key: new-stall-chase-clock-vs-sleep
      rounds:
        - 1
      status: resolved
    - key: d8-row-time-bound-phase-sum
      rounds:
        - 1
      status: resolved
    - key: declared-waits-miss-running-wait-rows
      rounds:
        - 1
      status: resolved
    - key: d13-triage-ignores-sub-beam-autonomy
      rounds:
        - 1
      status: resolved
    - key: intake-agent-powers-unbounded
      rounds:
        - 1
      status: resolved
    - key: d13-token-login-unpinned
      rounds:
        - 1
      status: resolved
    - key: d12-concludes-on-report-existence
      rounds:
        - 1
      status: resolved
    - key: intake-verb-no-machine-or-orch-bound
      rounds:
        - 1
      status: resolved
    - key: d4-no-grace-across-driver-death
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: d11-respawn-on-permanently-failing-issue
      rounds:
        - 1
      status: resolved
    - key: d13-bug-notes-can-be-lost
      rounds:
        - 1
      status: resolved
    - key: intake-role-parent-directives-parity
      rounds:
        - 1
      status: resolved
    - key: d4-attempt-number-key-vs-precedence
      rounds:
        - 1
      status: resolved
    - key: d7-two-lines-rationale
      rounds:
        - 1
        - 2
      status: open
      class: consistency
      severity: LOW
      fix: design-wrong
    - key: d7-verify-marker-bound-input
      rounds:
        - 1
      status: resolved
    - key: d6-two-bounds-combination
      rounds:
        - 1
      status: resolved
    - key: d3-repeat-bound-settle-read
      rounds:
        - 1
      status: resolved
    - key: d12-no-report-issues-stay-open
      rounds:
        - 1
      status: resolved
    - key: d15-release-refusal-way-forward
      rounds:
        - 1
      status: resolved
    - key: d11-interval-floor-behaviour
      rounds:
        - 1
      status: resolved
    - key: d5-unstamped-escalations-never-chased
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: d9-severe-cover-outlives-covering-stall
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: d15-intake-fold-carries-outsider-text
      rounds:
        - 2
      status: open
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: d13-watermark-mails-older-bug-notes
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
---
Round 2 resolved every round 1 key but two:

- `d4-no-grace-across-driver-death`: the grace and the live-strand check were added,
  but the stated purpose of the grace rests on a batten respawn that the review says never happens.
- `d7-two-lines-rationale`: the chase now replaces the notice,
  but with no chase time stated one hold still sends two lines.

The four new BLOCKING keys each sit next to a resolved round 1 key, in text that answered it:

- The wait-by-design exemption added for the park marker leaves escalations the orch must settle unchased.
- The narrowed one-chase cover can keep a severe stall silent after the covering stall ends.
- The author check on bug notes is bypassed by an intake fold.
- The triage state cannot tell a note present at the watermark from one labelled `bug` later.

The review also lists points below its incremental bar (D8's clock start, `lym board intake start` on an empty listing,
and a dropped `[dobby triage]` line), which are not findings and have no key.
