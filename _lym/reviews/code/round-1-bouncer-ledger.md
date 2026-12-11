---
round: 1
ledger:
    - key: tier0-test-in-tier1-broadsync-test-file
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: policy-fingerprint-linked-config-dir-eisdir
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: tenter-policy-watch-first-read-no-post
      rounds:
        - 1
      status: open
      class: decision
      severity: LOW
      fix: design-wrong
    - key: tenter-policy-change-line-overclaims-refusal
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: overview-omits-tenter-policy-watch-duty
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1, the first round, raised five findings.

- **tier0-test-in-tier1-broadsync-test-file** (F1, BLOCKING): the new tier0 test `TestSpawnDetachedPush_StartsNoPusherInsideATent` sits in the tier1 file `internal/fabricengine/broadsync_test.go`, against PATTERN-test-speed. The fix moves it to a new tier0 `internal/fabricengine/spawn_test.go`.
- **policy-fingerprint-linked-config-dir-eisdir** (F2, MEDIUM): `PolicyFingerprint` does not follow a linked config directory and fails on a link to a directory inside the policy. The fix changes how the walk resolves links, which is a contract change and needs a fresh review.
- **tenter-policy-watch-first-read-no-post** (F3, LOW decision): the first read sets a baseline silently. The parent must choose between (a) accepting and documenting that and (b) posting on the first read.
- **tenter-policy-change-line-overclaims-refusal** (F4, LOW): the change line and the doc wording claim a pull and a sure refusal. The finding gives the exact replacement wording.
- **overview-omits-tenter-policy-watch-duty** (F5, LOW): docs/overview.md lines 306, 756-760 and 990-991 leave out the new watch.
