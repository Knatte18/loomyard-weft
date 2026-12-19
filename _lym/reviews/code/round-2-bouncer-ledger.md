---
round: 2
ledger:
    - key: septim-osrelease-recording-hand-written
      rounds:
        - 1
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: kernel-release-recording-no-contract-test
      rounds:
        - 1
      status: resolved
    - key: gate-farm-doc-wsl-only-refusals
      rounds:
        - 1
      status: resolved
    - key: wsl-detection-narrower-than-inwsl
      rounds:
        - 1
      status: resolved
    - key: native-swap-way-forward-misses-non-fstab-swaps
      rounds:
        - 1
      status: resolved
    - key: modes-doc-comment-pinned-flag-tally
      rounds:
        - 1
      status: resolved
    - key: kernel-release-refusal-no-way-forward
      rounds:
        - 1
      status: resolved
---
Round 1 opened seven keys. Round 2 resolved six of them and leaves one open.

- The open key is the rebuilt `septim-osrelease` recording. The parent has ruled: the recording stays byte for byte, and only its entry in `lymnet/testkit/farmkit/probes/sources.yaml` changes. The round 2 fixer left that entry unchanged and gave the finding no disposition.
- The finding's class moved from `decision` to `design`, as the round 2 review files it, now that the choice is made. Its fix text fixes the result, so it is `mechanical`.
