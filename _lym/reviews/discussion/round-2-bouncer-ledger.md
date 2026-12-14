---
round: 2
ledger:
    - key: plugin-tree-install-condition-never-settles
      rounds:
        - 1
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: prechange-start-script-swaps-farm
      rounds:
        - 1
      status: resolved
    - key: build-id-offer-misses-partial-install
      rounds:
        - 1
      status: resolved
    - key: non-release-previous-lymfarm-runs
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: repin-carrier-bound-and-state-unstated
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: deploy-replacing-start-undefined
      rounds:
        - 1
      status: resolved
    - key: dev-listener-installs-over-dev-bin
      rounds:
        - 1
      status: resolved
    - key: unbounded-second-signer
      rounds:
        - 1
      status: resolved
    - key: refused-release-repushed
      rounds:
        - 1
      status: resolved
    - key: osl46-platform-deferred-research
      rounds:
        - 1
      status: resolved
    - key: static-lym-cgo-path-unproven
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: serial-lost-release-directory
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: deploy-package-doc-criterion-missing
      rounds:
        - 1
      status: resolved
    - key: dev-build-open-risk-already-settled
      rounds:
        - 1
      status: resolved
    - key: pin-outside-tent-guards
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: interrupted-plugin-mirror-loses-plugin
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
---
Round 1 opened 14 keys. Round 2 resolved nine of them, kept five open and added two.

- **Install condition:** the plugin tree comparison is still unsettled, because the mode in its listing follows the writer's umask. A new key covers a mirror interrupted between remove and recreate, which leaves a machine that counts as matching without the plugin.
- **Failure paths of a release's lymfarm:** the drop, refuse and fall-back rules are accepted as sound, but the existing paths do not reach them.
- **Trust:** `--repin`'s bound still misses its reach from a tent and the re-push after a same-key repin. A new key covers the pin file sitting outside every tent guard.
- **Grounding:** the static `lym`'s cgo parse on an older userland is still unobserved, and the install probe would not catch a failure there.
- **Lost release directory:** the way forward it names lets the key-holding machine install the farm's older release over its own deploy.
