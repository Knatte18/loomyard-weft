---
round: 1
ledger:
  - key: extensionless-remap-only-in-cardpackages
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: extensionless-file-removed-later-in-gated-set
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
---

Round 1 raised two findings, both new.

- `extensionless-remap-only-in-cardpackages` (F1): the parent-directory remap lives in `CardPackages`, while `CardTargetDirs` still returns an extensionless file as a directory to the batcher estimate, the batcher footprint and the created-directory check.
  Relabelled from `scope` to `design` by the judge.
  The review left unverified whether all those callers have a worktree root in reach.
- `extensionless-file-removed-later-in-gated-set` (F2): a file an earlier card writes and a later card removes still reaches `go test`.
  The behaviour predates the diff, and the review offers accepting the gap or building a rule for it.

The reported verify-gate failure itself was judged fixed.
