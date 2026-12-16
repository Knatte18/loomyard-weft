# Leave a hub-wide config write's push to the board's pusher

A hub-wide config write could block for many minutes when the network failed.
`lym config <module> --set` on a hub-wide module or the default layer, the editor save, `lym config preset` and `lym config reconcile --layer default --apply` committed in the Bolt checkout and then pushed it inline.
That push queues on the records store's push locks and on the machine's wait on the remote host.
The board's background pusher holds those while it waits out a network failure, so the write waited with it.

## What changes

- `newHubCommit` in `internal/configcli/hubwide.go` commits the module file under the board write lock, as before, and then starts the board's background pusher (`boardengine.SpawnSync`) instead of pushing.
  The write returns once the commit is made.
- `reconcileDefaultLayer` does the same after its commit.
- `startBoardPusher` is the one place both paths start the pusher.
  A pusher that fails to start is logged at Warn, and the commit waits for the next board push.
- `applyPreset` drops its branch for a failed push after a commit, and the answer drops its `notice` field.
  The commit seam no longer returns a push error, so that branch could no longer run.
- The package doc and the reconcile help text now say that the board's pusher pushes the commit.

## Design decisions

- Of the two ways forward, the write commits and leaves the push to the pusher.
  The other way was to hold the push lock only around the push itself.
  That would not help here: a push from the write would still wait on the machine-wide wait on the remote host, which a network failure sets.
  Keeping the write off the push lets it finish at once in every case.
- Pushes of the Bolt checkout now come only from the board's background pusher and the board's own sync verbs, so a config write takes no push lock.
  A hub-wide write already started the pusher through its event record.
  Starting it explicitly after the commit makes a write that records no event, such as a reconcile, get pushed too.
- A host wait taken while holding the remote-refs lock is a separate defect, and this change leaves it alone.

## Tests

- `TestConfigOverRealHub`: the hub-wide `--set` rows and the default-layer reconcile apply now assert that origin's board branch, as tracked in the Bolt checkout, does not hold the config commit.
  A test binary never starts the pusher, so on the old code these assertions fail: the inline push had moved the tracking ref onto the commit.
- `TestApplyPreset` loses its row for a failed push after a commit, since that path is gone.

## Merge danger

**Door:** two-way
**Blast radius:** config
