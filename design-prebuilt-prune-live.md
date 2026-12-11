# The gate prebuilt store prunes a binary a live gate run still uses

`prebuilt-prune-live` · Note · bug, gate

## What was seen

A landing gate's tier2 run of `gitexec-hardening` stalled for about 10 hours while the hub machine, and likely the farm machine, were hibernated.
Meanwhile gates in other worktrees stored a new prebuilt `lym`, and the store pruned the run's own binary,
so about 40 tests failed with `fork/exec .../_bolt/.lym/gate/prebuilt/lym-<key>: no such file`.

`storePrebuilt` (`internal/gaterun/prebuild.go`) marks a binary used once, when the run starts,
and `pruneStore` deletes every entry but the caller's own once it is older than `prebuiltRetention` (2h),
without knowing which binaries live runs still hold.

## Idea

Prune only binaries no live gate run holds, such as by a hold file per run that the prune reads,
or re-mark the binary as used while the run lives.
