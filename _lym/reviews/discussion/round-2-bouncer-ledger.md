---
round: 2
ledger:
    - key: unobserved-npm-vitest-facts
      rounds:
        - 1
      status: resolved
    - key: no-local-node-modules-install
      rounds:
        - 1
      status: resolved
    - key: npm-dependency-digest-on-wire
      rounds:
        - 1
      status: resolved
    - key: vitest-load-failure-reads-unjudged
      rounds:
        - 1
      status: resolved
    - key: red-first-shared-build-changes-python
      rounds:
        - 1
      status: resolved
    - key: counter-farm-placement-facts-hard-coded
      rounds:
        - 1
      status: resolved
    - key: parse-minted-csharp-id-callers
      rounds:
        - 1
      status: resolved
    - key: ts-test-helper-dirs-false-red
      rounds:
        - 1
      status: resolved
    - key: vitest-root-mismatch-unbounded
      rounds:
        - 1
      status: resolved
    - key: nested-tsconfig-alias-underselects
      rounds:
        - 1
      status: resolved
    - key: narrowed-vitest-no-test-files-fails
      rounds:
        - 1
      status: resolved
    - key: nested-workspace-lock-entries-dropped
      rounds:
        - 1
      status: resolved
    - key: unpinned-resolution-layout-cache-facts
      rounds:
        - 1
      status: resolved
    - key: node-layout-check-not-self-contained
      rounds:
        - 1
      status: resolved
    - key: per-run-npm-cache-link-seam
      rounds:
        - 1
      status: resolved
    - key: kept-tree-stores-node-modules
      rounds:
        - 1
      status: resolved
    - key: old-wheel-dirs-orphaned
      rounds:
        - 1
      status: resolved
    - key: usage-marker-not-trim-guard
      rounds:
        - 1
      status: resolved
    - key: authenticated-registry-no-local-cause
      rounds:
        - 1
      status: resolved
    - key: quarry-claim-covers-other-commit
      rounds:
        - 1
      status: resolved
    - key: d3-farm-test-needs-later-parts
      rounds:
        - 1
      status: resolved
    - key: farm-placed-worktree-lacks-environment
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: npm-ci-removes-node-modules-under-concurrent-run
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
---
Round 1's findings clustered in the vitest red-first and selection rules, the npm-lock farm design,
and the refactor of language branches into declared kinds.
Round 2 resolved all of them; the parent's and arbiter's added entries settled the unobserved npm and vitest facts.
Round 2's open findings both concern the lifecycle of the worktree's `node_modules`:
who creates it when tiers run on the farm (with the matching Python `.venv` case),
and what keeps a reinstall from removing it under a concurrent run.
