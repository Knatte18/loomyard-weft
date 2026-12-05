---
round: 2
ledger:
    - key: pytest-junit-farm-return
      rounds:
        - 1
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: red-first-collection-error-exit-2
      rounds:
        - 1
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: red-first-kept-source-module
      rounds:
        - 1
      status: resolved
    - key: red-first-py-only-checkout-false-red
      rounds:
        - 1
      status: resolved
    - key: red-first-shared-build-in-checkout
      rounds:
        - 1
      status: resolved
    - key: farm-lock-platform-packages
      rounds:
        - 1
      status: resolved
    - key: farm-wheel-abi3-filter
      rounds:
        - 1
      status: resolved
    - key: farm-listener-toolchain-resolution
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: scope-deleted-module-importers
      rounds:
        - 1
      status: resolved
    - key: uv-venv-facts-unpinned
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: red-first-conftest-import-exit-4
      rounds:
        - 1
      status: resolved
    - key: farm-python-programs-list
      rounds:
        - 1
      status: resolved
    - key: scope-inert-undefined
      rounds:
        - 1
      status: resolved
    - key: farm-criterion-second-call-kept-build
      rounds:
        - 1
      status: resolved
    - key: d9-criteria-in-this-run
      rounds:
        - 1
      status: resolved
---
Eleven of fifteen round-1 keys resolved.
Four remain open, each now with a named fix in the review.
D3's farm route still lacks a carrier for the JUnit option (F16).
D4's red rule still misstates pytest's exit code for an import error and names no channel for the judge to read the XML (F17).
D6 does not cover a farm that holds only the anchor's toolchain (F18).
The uv and venv facts are still deferred to the implementer rather than pinned by documentation (F19).
