# The gate prebuilt store prunes a binary a live gate run still uses

`prebuilt-prune-live` · Note · bug, gate, landing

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


## From issue #432

Imported from [issue #432](https://github.com/Knatte18/loomyard/issues/432).

Import note: the issue names files under `.lym/`, which is deleted with its worktree, so only what the issue quotes of them reached the board: `/_bolt/.lym/gate/prebuilt/lym-88ea759189eac9d8`.

## What happened

A `lym gate test --wait --gate finalize` run started in the evening, and the machine hibernated under two minutes into its tier2 run, for about ten hours.
After wake the run went on and failed with 54 tests.
The failures shown in the report are mostly of this form, with the hub path shortened:

```
lymbin: the prebuilt lym binary is missing or not executable: <hub>/_bolt/.lym/gate/prebuilt/lym-88ea759189eac9d8
fork/exec <hub>/_bolt/.lym/gate/prebuilt/lym-88ea759189eac9d8: no such file or directory
```

The next full gate run, after a parent merge, had one failing test.
Finalize judged the broken run as a real gate failure (`the verify's failed tests cannot run alone, so it is judged without a rerun`),
ended the fixer with `end=spent spent=2 cap=2` and halted `blocked`.

## Why it is abnormal

The hub's prebuilt store prunes entries by wall-clock age since last use (`prebuiltRetention`, two hours, in `internal/gaterun/prebuild.go`),
on the assumption that no gate run lasts that long.
Last use is marked when a run takes the binary, not while it runs.
A suspend or hibernate makes a live run's binary look old, and the next prebuild in the hub can remove it.
The deletion itself is not logged, so this cause is inferred: the store was written to after wake, and the binary was gone while the run's tests still ran.

## What to do

- Keep a stored binary for as long as a live run uses it, for example by a lock or lease per user that the prune checks, instead of age alone.
- Have the gate report a vanished prebuilt binary as a failure of the gate itself, so Finalize reruns the gate and spends no fixer attempt on it.

Provenance: task `gitexec-hardening`, note `loom-halt.md`.
