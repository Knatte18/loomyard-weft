---
round: 2
ledger:
  - key: tier0-test-in-tier1-broadsync-test-file
    rounds: [1]
    status: resolved
  - key: policy-fingerprint-linked-config-dir-eisdir
    rounds: [1]
    status: resolved
  - key: tenter-policy-watch-first-read-no-post
    rounds: [1, 2]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: tenter-policy-change-line-overclaims-refusal
    rounds: [1]
    status: resolved
  - key: overview-omits-tenter-policy-watch-duty
    rounds: [1]
    status: resolved
---
Round 1 raised five findings. Round 2 resolves four of them and carries one, now LOW.

- **tier0-test-in-tier1-broadsync-test-file**: resolved. The test now sits alone in the tier0 file `internal/fabricengine/spawn_test.go`, and `broadsync_test.go` has no net change.
- **policy-fingerprint-linked-config-dir-eisdir**: resolved. `PolicyFingerprint` resolves the root with EvalSymlinks and takes rel against the resolved root. An inner link to a directory fails with a named error, and a test row pins the linked root.
- **tenter-policy-watch-first-read-no-post**: still open. The arbiter's ruling arbiter-r1-69c39d chose option (a): keep the silent baseline and document it. The code matches the ruling, but the ruled sentence is missing from `watchTenterPolicy`'s doc comment and from the tenter policy watch section of `internal/dobbyengine/doc.go`. In round 2 this is F1, LOW consistency, and the fix is mechanical: the finding gives both sentences word for word.
- **tenter-policy-change-line-overclaims-refusal**: resolved. The wording now speaks of a change of content and of a refusal unless this machine already approved that content.
- **overview-omits-tenter-policy-watch-duty**: resolved. `docs/overview.md` now names the watch at all three sites.
