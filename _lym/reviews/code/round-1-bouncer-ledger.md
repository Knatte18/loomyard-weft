---
round: 1
ledger:
    - key: gitrepo-staged-probes-ignore-gitlink
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: confine-test-misses-submodule-recurse
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
---
Round 1 raised two findings. F1 is that gitrepo's `diff --cached --quiet` probes exit 0 for a staged gitlink under the new `diff.ignoreSubmodules=all`. F2 is that the confinement test does not pin `submodule.recurse=false`. Both are open and gating.
