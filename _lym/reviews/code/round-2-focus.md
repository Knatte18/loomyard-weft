---
round: 2
focus:
  - "internal/reedengine/serverpanes.go (SessionStrands, parseServerPanes, the listing format) against internal/reedengine/generation.go (adoptPaneGenerationLocked) and spawn.go (loadOrInitStateLocked): after a tmux session or server rebirth, when pane ids restart and reed.json still holds old bindings, does the listing judge every recorded binding, selvage included, as Engine.Status would? Follow the result into internal/creelengine/deliver.go and identity.go (paneOfPeer), and check that the recordings under internal/testkit/tmuxrec/testdata match the argv the code now sends."
  - "internal/creelcli/delivery_test.go against PATTERN-test-stand-ins: is the strand listing that reedengine fills in production driven by the real module, or does any test double hand-write its output? Check that every assertion the file held at the review base is still held at the same strength, here or in another test file, or is named by a Loosened-Check trailer."
  - "internal/creelcli/delivery.go (worktreeStrands, worktreeStepError, errWorktreeGone): when a worktree directory is removed during the listing step, is that skip path exercised by a test, and does _lym/landing/summary.md describe its behaviour and any dropped test rows as the diff leaves them?"
---

The entries cover the areas where the change from a per-worktree status read to one server listing moves behaviour or its test coverage.
