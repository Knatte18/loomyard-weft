# Remove the git shim, the strand broker and the host git

Tenting is on its way out, and this change removes the way out of a tent.
A session inside a tent reached git's write commands, the terminal server, a sandbox hub and a host-run merge through three parts that existed for it alone:

- the git shim: `internal/gitshim`, `internal/gitshimcli` and the `shim` value of `shuttle.tenting`;
- the strand broker: `internal/strandbroker`, creel's `broker-*` verbs, `lym loom broker-run`, `lym shuttle join`, and the tented branches of the loom, webster, reed, orch, shuttle, fabric and sandbox commands;
- the host git the broker ran: the `host*` files of `internal/fabricengine`, `internal/fabriccore/hostrun.go`, the own-branch code of `internal/gitrepo`, the file access in `internal/fsx` and `internal/lock` that follows no symlink, and the check at a session's start that the host git policy is approved.

Nothing outside a tent used the broker or the shim, so no part of either is kept.
Its one use in the farm listener, placing a caller in its worktree, applied to tented callers only.
The removed code is readable at the tag `before-tenting-removal`.

## What changes outside a tent

A command that had a tented and a plain branch keeps the plain one, with the same behaviour. The differences are:

- `shuttle.tenting` takes `true` or `false`. A config that still holds `shim` reads as off, so an old file does not stop a session. The status bar and the hub view lose their `shim` button.
- git started by the creel daemon creates reflogs as git does everywhere else. They were off only because a confined session could plant a symlink where a new one would go.
- A session that started with `shim` and is resumed after this change still has the old shim directory first on its PATH, where `git` now fails. Start such a session anew.

## What changes inside a tent

`shuttle.tenting: true` still starts sessions in a tent, but such a session has no way left to write git or reach the terminal server:

- The merge steps of `lym fabric` are refused there, like its other verbs that write the code store.
- The reed, loom, orch, beam, batten and burler verbs that used the broker, or were refused by name, now take the plain path and fail where the tent blocks the terminal server's socket.
- The farm listener refuses every tented gate call.
- The shipped agent policy no longer declares `git_shim_dir`. A hub whose approved copy still declares it is refused at a tented start until the operator installs and approves the shipped policy.

The rest of `internal/tenting`, `lym tenter` and the wrap around sessions and code runs stay, and so does what protects without a tent: the overrides of a repository's hooks and program-naming config keys in `gitexec`, and the refusal of executable files in the worktree config layer.

## Left on disk

Nothing deletes the directories `git-shim`, `tenter-git` and `lym-host` under lym's per-user state directory, or the broker's run directories there. They are unused and can be removed by hand.

## Not run

The packages compile and vet clean on Linux. No test was run on this change while it was written.

## Merge danger

**Door:** two-way
**Blast radius:** sessions
