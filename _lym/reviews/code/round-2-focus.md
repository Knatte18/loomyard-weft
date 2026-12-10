---
round: 2
focus:
  - "internal/hardencli/cli.go commitSandboxConfig: a sandbox hub's prime now has no worktree layer of the loom config. Does the friction.model override reach a layer the prime loads (the Bolt checkout's loom.yaml) and get committed there? Is the write path allowed under PATTERN-fabric-boundary? Is the path driven by a test?"
  - "internal/dobbyengine/config.go LoadConfig per-task loop: the Bolt beam.yaml is now P0's own file. Is a per-task value from that file (origin LayerDefault) checked on write through `lym config beam` in the prime, and on load? Or can an invalid value such as autonomy=maybe still be written and committed?"
  - "internal/hubreconcile/primefold.go foldPrimeFile and foldPrimeConfig: when the prime's or the board's file does not parse, does the walk give a way forward that names the file? Or does it fail every walk with only 're-run this command'?"
  - "internal/hubreconcile/primefold.go renamePrimeBeamValues: when RenameWorktreeValues reports a held account number (a letter missing from the committed list, or claude.yaml uncommitted), does the prime's beam.yaml still fold the number into the Bolt beam.yaml while the stamp is written? Is that case covered by a test with the prime as fixture?"
  - "internal/hubreconcile/walk.go Ensure stamp check (repoDefaultAbsent): does a per-worktree module's config file that reappears in the prime's anchor after the hub was stamped make the stamp stale? If it does not, does the Old builds claim in _lym/landing/summary.md, that this build's next walk folds such files, still hold?"
  - "internal/hubforge/seed.go SeedConfig and its callers (orchcli smoke_cycle_test.go, smoke_live_test.go, loomcli smoke_helpers_test.go, integration_parkedresume_test.go), plus webstercli's seedBoltConfig and reedcli's seedBoltReedConfig: do tests that read a seeded value in the prime seed a layer the prime loads? Is the shared fixture support kept in hubforge per PATTERN-test-isolation, or duplicated per package?"
---

Each focus entry names a gating site from round 1 for the next reviewer to settle afresh. The LOW items are left to the reviewer's own pass.
