# Remove the git shim, the strand broker and the host git

Tenting is leaving Loomyard, and this change removes the way out of a tent.
A session inside a tent reached git's write commands, the terminal server, a sandbox hub and a host-run merge through three parts that existed for it alone:

- the git shim: `internal/gitshim`, `internal/gitshimcli` and the `shim` value of `shuttle.tenting`;
- the strand broker: `internal/strandbroker`, creel's `broker-*` verbs, `lym loom broker-run`, `lym shuttle join`, and the tented branches of the loom, webster, reed, orch, shuttle, fabric and sandbox commands;
- the host git the broker ran: the `host*` and `tentrecords` files of `internal/fabricengine`, `internal/fabriccore/hostrun.go`, the own-branch code of `internal/gitrepo`, the file access in `internal/fsx` and `internal/lock` that follows no symlink, and the check at a session's start that the host git policy is approved.

The removed code is readable at the tag `before-tenting-removal`.

## What is kept

Nothing outside a tent used the broker or the shim, so no part of either is kept.
The broker's one use in the farm listener placed tented callers only.

Two functions shared a file with the removed code and still have a use, so they moved to files of their own with unchanged behaviour:

- `MergeTreeStages`, now in `internal/gitrepo/mergetree.go`, which the landing chain in `internal/fabricengine` uses.
- `InCodeStore`, now in `internal/tenting/codestore.go`, which `lym fabric` uses to refuse writes to the code store inside a tent.

Their tests, `TestMergeTreeStages` and `TestInCodeStore`, moved with them.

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

The rest of `internal/tenting`, `lym tenter` and the wrap around sessions and code runs stay for later changes.
So does what protects without a tent: the overrides of a repository's hooks and program-naming config keys in `gitexec`, and the refusal of executable files in the worktree config layer.

## The hardener sandbox test

`TestSandboxVerbs` in `internal/hardencli` checks its refusals on the worktree the rest of the flow uses, instead of making a second one.
The package had outgrown its cost baseline before this change, and now starts 313 processes instead of 340. Every assertion is kept.

## Left on disk

Nothing deletes the directories `git-shim`, `tenter-git` and `lym-host` under lym's per-user state directory, or the broker's run directories there. They are unused and can be removed by hand.

## Not run

No live LLM session was started inside a tent on this change.

## Merge danger

**Door:** two-way
**Blast radius:** sessions
