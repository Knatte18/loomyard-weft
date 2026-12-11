---
round: 2
focus:
  - "Trace a real `lym fabric clone` of a new hub through CloneAndWire in internal/fabriccli/clone.go: the configsync.ReconcileHubWideAt call, the board commit, then hubreconcile.Ensure and the walk in internal/hubreconcile/walk.go. Settle whether loom.code.auto_accept and orch.remote_control can still be flagged or mailed on that path, and whether every registered reinterpretation's marker ends up tracked on the board."
  - "Check any first-write marking against a join of an existing hub, a failed clone that is abandoned, and a board reaching the walk by another path. Settle whether a hub that is not new can have a reinterpretation marked without being judged."
  - "Check the tests of the first-config-write behaviour, in internal/hubreconcile/ensure_integration_test.go and internal/fabriccli. Settle whether their board state is one a production path produces, whether they would fail without the behaviour they pin, and whether a process-global notifier installed through hubreconcile.InstallNotifier is safe for the other tests in the package."
  - "Compare the statements about where a hub's first config write is settled in internal/hubreconcile/doc.go, the reconcileHubWide comment in internal/hubreconcile/walk.go, the `Config reinterpretation` rule in pattern/PATTERN-config-layers.md and _lym/landing/summary.md with what the code does."
  - "Check the `outcome` in the preamble of docs/research/typescript-hub-trial.md and the matching `Outcome:` line in docs/research/README.md against pattern/PATTERN-research-preamble.md, given that the change addresses the study's `fresh-hub-reconcile-notice` gap."
---
