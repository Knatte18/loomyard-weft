# Leave the push of a `lym config` hub-wide write to the board's pusher

A hub-wide write by `lym config` committed in the Bolt checkout and then pushed inline.
That push waits on the records push locks and on the machine's wait on the remote host.
The board's background pusher can hold them for many minutes while it waits out a network failure,
and in the lyt trial a config write blocked with it for about ten minutes.

The hub-wide writes of `lym config`, its presets and `lym config reconcile --layer default --apply`
now commit under the board write lock, start the board's background pusher and return.
The hub-wide config heal of `lym fabric reconcile` is unchanged:
it still pushes inline and so still waits on the push locks.

## What changes for the caller

- Success means the change is committed in the Bolt checkout, not that it has reached origin.
- A push failure is no longer part of the command's answer.
  The default-layer reconcile's "did not push" error is gone, and so is the preset's `notice` field.
- A pusher that fails to start is logged as a warning, and the commit waits for the next board push.

## Design decisions

- The write never pushes, rather than the pusher narrowing how long it holds the lock.
  This takes the config write off the push locks and the remote-host wait altogether.
- The pusher is started through `boardengine.SpawnSync`, so its exceptions apply.
  Inside a tent no pusher starts, and the commit waits for the dobby's tick to start one.
- The pusher is started only when the write produced a commit.

The research study of the trial and its index entry record the outcome.

## To check by hand

- Not tried on a live hub: with the remote unreachable and the board's pusher waiting on it,
  a `lym config <module> --set` on a hub-wide module returns at once.
- Not covered by the tests: the started pusher carries the config commit to origin.
  A test binary never starts the pusher, so the integration test asserts only that the commit is still unpushed.

## Merge danger

**Door:** two-way
**Blast radius:** config
