---
dispositions:
  - id: F1
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
---

# Code review round 1: fixer report

## Changes

- **F1** (`0580d9013`): the fabric clone passes `gitrepo.CloneQuery{}` again, and `CloneQuery.Config` is gone.
  The summary's `CloneQuery` bullet is removed.
  A hub's first pair add writes `gc.auto` and `maintenance.auto` again, so one pair add is now 37 git processes, not 33.
  The summary's figures say so.
- **F5** (`e0824406f`, `5267c495e`): `DropRemoteTracking` skips `update-ref -d` only when `readsInProcess()` holds,
  and `headLacksUpstreamInProcess` returns false when it does not.
  I read `readsInProcess` (`internal/gitrepo/inprocess.go`): it answers false for a ref backend other than files.
  No test builds a reftable store, so the reftable HEAD read the review describes remains unverified here.
- **F6**: the summary's last figures line gives 5,490 tier1 git calls for `internal/fabricengine` from `lym gate report`,
  measured on this tree after F1, and states that the report holds no tier1 figure from before the change.
  The 5,819 and 5,466 figures are removed.
  The review's 5,060 was measured before F1, on another host.
- **F7** (`b9ce82d3c`): the first board entry of a slug decides its done mark.
- **F8** (`c49b6c202`): `repairMovedWorktreeInProcess` leaves a relative `gitdir:` line to git's repair.
  `dotgit.ReadGitFile` is now exported.
- **F9, F10** (`c05d79a22`): the hook uses `$(pwd -P)`, and its comment names the working directory.
- **F11**: the census reproduced the 56.
  The two added processes were `git remote get-url gc.auto=0`, one per store clone:
  the network-verb gate in `internal/gitexec` read the value after `--config` as a remote name.
  F1 removes that path.
  On this tree a hub build is 54 processes and a hub build plus one pair add is 91, and the summary's table says so.
  To confirm the cause I put the two `--config` arguments back in `Clone` for one census run, then removed them.
- **F12**: the summary's blast radius is `git`.

The summary also follows F5 and F8 in its "What changes" bullets and F9 in its hook bullet, and its design decisions use the new figures.
`lym loom validate-description` passes.

No test was added or changed, so none was red-checked.
`lym gate test --guards --upto 2` passed over `internal/fabricengine`, `internal/gitrepo` and `internal/dotgit` with the F1 and F5 to F10 code.
After it, only comments changed, and `lym gate test --guards` passed again.

One thing outside this round's findings:
the gate in `internal/gitexec` still misreads a `git clone --config <key>=<value>` argument as a remote.
No caller passes `--config` to a clone on this tree.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, the `HasUnpushed` and `DropRemoteTracking` doc comments lacked F5's condition: fixed (`5267c495e`).
- fix-proposal: no findings.

## Disputed

## Deferred

## Handed to the parent

## Rulings
