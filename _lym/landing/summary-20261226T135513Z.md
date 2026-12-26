# Keep a hub's farm files on disk or in RAM, as the hub sets

A farm kept every hub's caches and run files in a RAM root of 16 GB or more.
A few runs at once filled it, and the caches were lost whenever the farm was turned off.
A hub now says where its files lie, with `gate.farm.storage: disk|ram` in its gate config, and `disk` is the default.

## What changes

- The farm server has a second root, `disk` below its install directory, beside the RAM root.
  Both are laid out alike, with directories per peer, and a run sees its files at the RAM root's path in either case.
- Each lease request carries the hub's storage, and the grant says where the files lie.
  Nothing of a `ram` hub, compiled code included, reaches the disk root.
  Toolchains hold no hub's code and stay shared.
- `lym peer disk-root [off|on|<bound-mb>|auto|empty]` is the farm machine's own say.
  By default disk is allowed, bounded by 200 GB or half of what the disk could give the root, where that is less.
  A `disk` hub runs in RAM on a machine that allows no disk, and its call says so.
- The disk root drops every item no run has used for a day.
  It also drops what a dropped peer left, what a hub that changed to `ram` left, and what an earlier server's runs left.
  Over its bound, or with the disk short of space, it is trimmed further and new runs wait, as for the RAM root.
- A grant marks the Go modules and NuGet packages it names as used, so their last use is a real one.
- Where disk is allowed, the server empties the RAM root's caches an hour after the last run there.
- `lym gate status` shows `ram_root` and `disk_root` with their size, free space and bound.
- A farm or hub of an earlier build keeps using the RAM root.
  A `disk` hub's call says so when the farm is the older end; an older hub names no storage and prints nothing new.

## Decisions to review

- **A grant walks no cache on disk.**
  Trims and clean-ups measure the disk root.
  Between them the change of the disk's free space stands for what the root gained, so the files of running runs count too.
  Another program that fills the disk counts against the root until the next measure.
  Before the first measure after a start, only the free-space floor holds a grant.
- **One queue serves both roots.**
  A request that waits at its head, also for a trim, holds back those behind it, also ones for the other root.
- **The RAM root keeps its size.**
  A tmpfs takes memory only for the files in it, so emptying it gives the memory back.
  The Windows and peer setup scripts therefore need no change, and no machine has to run them again.
- **A peer's caches do not tell its hubs apart.**
  When one hub changes to `ram`, all of that peer's shared caches on disk go, and its other hubs fill theirs anew.
  This happens at the changed hub's next run on that farm; without one, the daily clean-up takes the files.
- **`empty` is an order in the peer record**, which the running server carries out within about a minute.
  What a run under way may use goes once that run has ended.
- **On a machine that serves as the operator's own user**, the caches used to lie in `farm-own-user/stores`.
  They now lie in the root of their hub.
  The old ones are removed at the server's first start, and the empty directories left there record each peer's subordinate id.

## Tests

Two new test functions cover areas no test did, which raises the test count of `lymnet/farmserve`:

- `TestACleanUpOfTheDiskRootRemovesWhatNoRunUsedForADayAndWhatItsOrdersName`: what a clean-up removes and keeps;
- `TestAHubsFilesLieInTheRootOfItsStorageAlone`: a real server's run under each storage leaves no file in the other root.

`TestScheduler` gains a subtest for a trim of one root beside a run on the other.
To check by hand, since no test covers it: a WSL farm under a farm user, with `lym gate status` before and after `lym peer disk-root empty`.
Disk was not measured against RAM for speed.

## Merge danger

**Door:** one-way
**Blast radius:** farm

The door is one-way because hubs get the new `farm.storage` key in their gate config, which an earlier build does not know.
