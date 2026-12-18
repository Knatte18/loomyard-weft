---
round: 1
ledger:
    - key: repeated-literals-against-code-conventions
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: wsl-undetected-without-distro-env
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: keeplinger-fails-for-unlogged-nonlingering-user
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: powershell51-tailscale-stderr-ends-retry
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: wsl-shutdown-way-forward-leaves-farm-down
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: windows-script-path-not-printed
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: ownuser-wsl-told-it-lacks-windows-script
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: setup-order-offer-before-peer-start
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: ownuser-walkthrough-missing-peer-start
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: docs-claim-script-installs-language-packages
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: windows-script-test-checks-dropped
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: reused-pid-reads-as-server
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: units-lose-state-home-env
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: batch-file-lost-across-wsl-shutdown
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: hold-window-title-departs-from-d10
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: migration-text-credits-script-with-key-auth
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: overview-package-lines-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 is the first round and has no earlier ledger.
It raised 17 findings, F1 to F17, in the order of the ledger above, and all are open.
F1 is BLOCKING and cites the repository's code-conventions entry, so it keeps its class and severity.
F2 to F8 are design-class MEDIUM and also gate; the rest do not gate alone.
