---
round: 1
ledger:
    - key: plugin-tree-install-condition-never-settles
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: prechange-start-script-swaps-farm
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: build-id-offer-misses-partial-install
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: non-release-previous-lymfarm-runs
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: repin-carrier-bound-and-state-unstated
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: deploy-replacing-start-undefined
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: dev-listener-installs-over-dev-bin
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: unbounded-second-signer
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: refused-release-repushed
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: osl46-platform-deferred-research
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: static-lym-cgo-path-unproven
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: serial-lost-release-directory
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: deploy-package-doc-criterion-missing
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: dev-build-open-risk-already-settled
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 opened 14 keys and resolved none.
The findings cluster in four areas:

- **When a release is offered and installed:** the plugin-tree comparison, the build-id offer test, the repeated push of a refused release and the dev-build listener.
- **Paths that can still run a build that is no verified release:** the pre-change start script and the previous `lymfarm`.
- **Trust:** the `--repin` carrier and bound, the second signer and the serial after a lost release directory.
- **Claims not yet grounded:** the static `lym` on the cgo parse, OSL46's platform, the deploy's replacing start, the deploy package doc and the dev-build open risk.
