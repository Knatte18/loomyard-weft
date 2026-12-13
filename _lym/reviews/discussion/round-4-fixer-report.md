---
dispositions:
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
---

# Fixer report, discussion round 4

Each finding's premise was checked against the code before the change:
`mergeflow.go`'s `mergeRefusal`, `MergeContinueRule` and `placeStagedPaths`, and `merge.go`'s `readStarts`, `readUpToDate`, `readHeads`, `runMergeStart` and `runMergeConclude`, for F11;
`moveRemoteTaskBranch` and `resetMergeSides` in `destroy.go` and `remoteonly.go`, for F12;
the agent policy's `read_only` section, `tenting.go:474` and the tenter README's Read-only paths section at the pinned version, for F13;
`lymdirs`, `tenterreach.go:80-82` and `PATTERN-lym-files`, for F15.

## Changes

- F11 (D10): each `fabric-merge` step runs fabric's existing flow (`MergeInRule`, `MergeStageResolvedRule`, `MergeContinueRule`, `MergeAbortRule`) with its refusals, stated per verb;
  `readStarts`, `readUpToDate` and `readHeads` read the own branch by name; only the runners that follow HEAD or write the index get plumbing-and-confined forms, and new rules live in `fabriccore` with tier-0 rows.
  A clean non-fast-forward `merge-in` concludes in the same run. The tented merge criterion gains the two-parent clean merge and the no-commit continue after a tented `reset --hard`.
- F12 (D10, Constraints, PATTERN changes, criteria): the push stays.
  The run refuses when origin's branch holds commits the own branch lacks, judged on the branch read by name, and leases on the tip it read; `RemoteOnlyCommits` is named as unusable as is.
  A `PATTERN-tent-exits — changes:` bullet (rule text 275 characters, under the 280 cap of `internal/pattern/check.go:25`) and a `Review:` criterion for its GitHub writes section are added, with a refusal row in the tented criterion.
- F13 (D6, D7, D8, D9, Constraints, Auto-mode, Open risks, criteria): the host-git policy pins `commondir` (`missing: skip`), the worktree's `.git` (`type: file`, a key the tenter README confirms) and `config.worktree` (`missing: forbid`);
  D7's bound states that nothing is mounted without the `namespaces` layer.
  The broker refuses every operation in the prime. D8 states the prime's `git-dir` grant covers the common dir, and that under `namespaces` `git-commondir`'s `missing: refuse` refuses a tented prime start (read from the README, not run).
  The tenter Constraints bullet no longer says `read_only` is unused. The tier-1 host-git criterion gains the `commondir` write row.
- F14 (D7, criteria): every unconfined ref update runs with `--git-dir=<common dir>`, and the D6 detached-HEAD write is a no-follow host file write; the rationale names the reflog symlink behaviour as read, not run, and the host-execution criterion gains the `logs/HEAD` symlink row.
- F15 (D7, Constraints, Auto-mode, PATTERN changes, criteria): `lym-host` lies under lym's per-user state directory, which `tentGuards` already probes; the tent reads the index copy and cannot write it.
  A `PATTERN-lym-files — changes:` bullet (276 characters) and a `Review:` criterion cover the per-stage directories outside `lymtemp`.
- `support-log.md` gains a Round 4 entry.

## Self-check

- fix-consistency, MEDIUM, `merge-stage` runner missing from the "only the runners" sentence: fixed (the code side of `runStageResolved` is named).
- fix-consistency, LOW, "That target" no longer reads as the report head: fixed (renamed "The report head").
- fix-consistency, LOW, D9 criterion lacks the prime refusal: fixed (row added).
- fix-claims: no findings.
- fix-proposal, MEDIUM, "the one GitHub write a tent can cause" ignores the background pusher: fixed (now the one push a tent requests and the one that can rewind origin, in D10's bound and the Constraints bullet).
- fix-proposal, LOW, worktree reflog misses brokered moves: fixed (D7's bound names `<branch>@{n}` and `git reflog <branch>`).
- fix-proposal, LOW, stage directories outside `lymtemp` lose `Root.Sweep`: fixed (one directory per hub under `lym-host`; removal on every return path and at daemon start; the `PATTERN-lym-files` Review criterion names it).
- fix-way-forward, MEDIUM, the origin-only refusal inherits an in-worktree `git merge` way forward a tent cannot run: fixed (the operator's `ours` merge and reset from a host shell).
- fix-way-forward, LOW, the prime's refusal under `namespaces` is tenter's exit 125 with no way forward: fixed (D9 refuses a tented prime launch before tenter starts, whatever the layers; D8 and Open risks follow).

## Disputed

None.

## Deferred

None.

## Rulings

None.
