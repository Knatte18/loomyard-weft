# fabriccli: fold the tests into broad flows to cut git processes

The tests of `internal/fabriccli` are folded into fewer, broader flows that walk shared fixtures step by step.
Git process starts are what make this package's tests costly.
Only tests and the git-call research note with its index entry change.

A whole run of the package's integration tests goes from 4,997 git processes to 3,971, a fall of 21 percent.
That is short of the halving aimed for.
The remaining cost is mostly the verb runs under test rather than the fixtures.

What moved:

- The clone, engine-refusal, config-reinterpretation and worktree-seam tests are one `TestCommand_CloneFlow`,
  so the clone it checks now runs under a failing seam.
- The push/status, skip-push and hub-mutation scenarios are one `TestCommand_PushAndSyncFlow`.
  The leftover-warp refusal of `add` moves to `TestCommand_AddAndReconcileOverOneHub`,
  where a warp branch made directly on origin replaces the add, land and remove cycle that left one behind.
- The landed-pair hub template is gone; the remove scenario lands a copy of the one-pair hub itself.

## Dropped assertions

Held by tests in lower layers:

- The refusal to resume a killed anchor move over a file written after the kill:
  the `UnaccountedMoveChanges` and `MoveRecord` rows in `internal/fabriccore/anchor_test.go` hold the rule and its message.
- `remove --force` and `remove --remote` refusing an owed landing:
  `internal/pairteardown`'s `TestTeardown_CallSequence` holds the refusal.

Covered in part by a case that stays in this package:

- The dropped-landing removal without flags: `ADroppedLandingIsRemoved` now runs it with `--remote` only.
- The dry-run pass over the origin-only weft sweep.
  `CleanupRemoteAloneWithoutApplyDeletesNothing` holds only that a pushed local orphan survives without `--apply`.
  No other test was found that holds what a dry run reports and keeps for branches only origin holds.

Held nowhere else:

- A killed anchor move resuming to completion once the file is gone:
  the committed marker at the new anchor, the records moved and the move record removed.
- A healthy clone printing `seam_warning` present and empty.
  `TestCloneAndWire_RendersThePrimeThroughTheHeddleSeam` still requires no warning, but passes if the field is absent.
- Checkout and reconcile adopting an origin weft branch that an archive tag covers.
  `resolveWeftBranch` reads no tag.

## To check

- Forking a weft branch when the weft repo has no origin remote:
  `CheckoutForksWithoutOriginRemote` and `ReconcileForksDormantWeftWithoutOriginRemote`
  in `internal/fabriccli/adoptremote_integration_test.go`.
- A child forked before its parent's anchor move:
  the child-fork subtest of `TestCommand_Anchor` in `internal/fabriccli/anchor_integration_test.go`.
- The healthy clone's empty `seam_warning`, listed above: decide whether that loss is acceptable.
- Tearing down a pair landed with pushes off while they are still off:
  the `PushesOffStillOff` case in `internal/fabriccli/removelanding_integration_test.go`.
- Some lookups still fall back to running git for `remote get-url` or `config --list`,
  in `internal/gitrepo/pushdestination.go`, `internal/gitexec/remoteurl.go` and `internal/gitexec/repoconfig.go`.
  No issue tracks them, and whether this package's tests reach them is unmeasured.

## Merge danger

**Door:** two-way
**Blast radius:** fabriccli
