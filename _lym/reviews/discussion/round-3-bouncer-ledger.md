---
round: 3
ledger:
  - key: pytest-junit-farm-return
    rounds: [1, 2]
    status: resolved
  - key: red-first-collection-error-exit-2
    rounds: [1, 2]
    status: resolved
  - key: red-first-kept-source-module
    rounds: [1]
    status: resolved
  - key: red-first-py-only-checkout-false-red
    rounds: [1]
    status: resolved
  - key: red-first-shared-build-in-checkout
    rounds: [1]
    status: resolved
  - key: farm-lock-platform-packages
    rounds: [1]
    status: resolved
  - key: farm-wheel-abi3-filter
    rounds: [1]
    status: resolved
  - key: farm-listener-toolchain-resolution
    rounds: [1, 2]
    status: resolved
  - key: scope-deleted-module-importers
    rounds: [1]
    status: resolved
  - key: uv-venv-facts-unpinned
    rounds: [1, 2, 3]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: red-first-conftest-import-exit-4
    rounds: [1]
    status: resolved
  - key: farm-python-programs-list
    rounds: [1]
    status: resolved
  - key: scope-inert-undefined
    rounds: [1]
    status: resolved
  - key: farm-criterion-second-call-kept-build
    rounds: [1]
    status: resolved
  - key: d9-criteria-in-this-run
    rounds: [1]
    status: resolved
---
One key remains open, `uv-venv-facts-unpinned` (F20, carrying F19).
Its documented facts are now pinned.
What is left is whether a uv-managed CPython runs from the directory the farm copies it to, which D6 and D5's kept build rest on.
The writer cannot observe it under `shuttle.deny_python`, so the run's parent chooses between accepting the gap with its cost stated and having it observed once from the prime worktree.

The farm's JUnit carrier (F16), the red-first exit-code rule and judge channel (F17)
and the farm listener's toolchain resolution (F18) are resolved.
The round-3 review found no new defect on a changed hunk.
