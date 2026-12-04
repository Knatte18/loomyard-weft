---
round: 1
ledger:
    - key: project-references-sent-as-packages
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: lock-file-projects-send-unread-lower-bounds
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: goal-farm-proof-run-not-made
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: mechanical
---
Round 1 opened every key, from the new read of target dependency ranges in `internal/farmlisten/dependencies.go`.

- `project-references-sent-as-packages` (F1): a referenced project is named as a NuGet package, and the send is refused with `ErrPackagesLacking`.
- `lock-file-projects-send-unread-lower-bounds` (F2): a project with a `packages.lock.json` also gets target lower bounds named.
  The review marks as unverified that a lock-file restore never fetches such a bound.
- `goal-farm-proof-run-not-made` (F3): the tier2 `--host farm` run on lym-csharp is deferred with no recorded parent ruling.
  Its fix is to leave the code in place and defer the finding to the run's parent.
