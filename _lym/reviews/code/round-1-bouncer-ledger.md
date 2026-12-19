---
round: 1
ledger:
    - key: septim-osrelease-recording-hand-written
      rounds:
        - 1
      status: open
      class: decision
      severity: BLOCKING
      fix: design-wrong
    - key: kernel-release-recording-no-contract-test
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: gate-farm-doc-wsl-only-refusals
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: wsl-detection-narrower-than-inwsl
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: native-swap-way-forward-misses-non-fstab-swaps
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: modes-doc-comment-pinned-flag-tally
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
    - key: kernel-release-refusal-no-way-forward
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 opened seven keys, all still open.

- The two BLOCKING ones both concern the new kernel-release recording: it was rebuilt by hand rather than recorded, and no contract test holds it to a real host. The first waits on a choice by the run's parent.
- The MEDIUM one is the operator doc still listing WSL-only refusals for every machine.
- The rest are WSL detection narrower than `peerservice.InWSL`, a native swap remedy that names only `/etc/fstab`, a pinned flag count in a doc comment, and a refusal line with no way forward.
