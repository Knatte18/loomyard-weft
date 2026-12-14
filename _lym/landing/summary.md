# Run tented merge steps and Master's webster reset on the host

A tented session is about to lose its write access to the code store,
which would break a merge task's `lym fabric merge-in`, `merge-stage`, `merge --continue` and `merge --abort`,
and Master's `lym webster reset --to report-head`.
Inside a tent these now run on the host, through the strand broker, on the pair's own branch.
The other `lym` verbs that would write the code store from a tent refuse or stop writing it.
This change leaves the agent policy's write grants as they are.

## What changes inside a tent

Each tented start and revival now sets `LYM_CODE_STORE` and `LYM_WORKTREE`.
The `lym fabric` verbs and `webster reset` count as tented when the repository they act on is that code store,
so in other repositories, such as a harden sandbox hub, they run as before.
`MergeTree` and the beam verbs below change in every repository inside a tent.

- The four merge steps run as the new broker kind `fabric-merge`, admitted only from a merge task's writer.
  `merge-in` merges the parent branch the origin records name, whatever `<branch>` says,
  and `merge --continue` refuses `-m`.
  Their envelopes carry an empty mutation record.
- `webster reset --to report-head` runs as the new kind `webster-reset`, admitted only from the worktree's Master strand.
  It moves origin's branch with a leased push, then the local branch, then the index and the worktree.
  Every other reset target refuses.
- Other `lym fabric` verbs that write the code store refuse before any git call, naming the host shell,
  whatever the role; readers and `commit` still run.
  An orch can no longer `fabric add` from a tent, and a darn writer can no longer add, remove or push bench pairs.
  The bench role text covers the bench pair's `add` and `remove`,
  and the shed driver guide covers its repair verbs and a mid-run `merge-in`.
- `gitrepo.Repo.MergeTree` writes its objects to a private temporary directory, so the returned tree does not stay readable.
  `BuildLandingChain` now uses `MergeTreeStages`, which keeps the tree it commits.
- `lym beam ready` and `merge-parent` do not fetch, and judge on the tracking refs as they stand.

## Design decisions

- **The host never follows the worktree's HEAD to decide what to move.**
  The session can rewrite HEAD mid-run, so the branch comes from the pair's slug,
  and every ref move is a compare-and-swap from the tip read earlier.
  Ref moves and commits are made by plumbing on the common git dir.
  Git that reads or writes the worktree or its index for the run is confined under a new tenter policy,
  `internal/tenting/hostgitpolicy/grants.yaml`, which grants no network and no write on the common dir's refs or logs.
  The worktree's own admin dir stays writable.
- **Files the session can write are not trusted.**
  lym's own reads and writes of them follow no symlink, a stage works on a private copy of the index under `lym-host`,
  and gitlinks under the staged paths refuse.
  `fabric-merge.json` is checked against facts the host reads itself:
  an abort restores only the own branch's tip, and a continue takes a second parent only from the parent branch.
- **Host runs create no new reflog, but git still appends to one that exists.**
  A linked reflog of the moved branch refuses.
  `gitexec.StopReflogs` is process-wide, and `lym loom broker-run` sets it around each of the two kinds.
- **Known bounds.**
  The refusal of linked git files is a check before the write, so a link planted after it is not seen,
  including by the unconfined records-side git.
  The objects directories are not checked, so git writes loose objects through a link planted there.
  On a host without tenter's `namespaces` layer, the policy's `read_only` pins do not hold.
- **The push under held locks is new.**
  `UpdateRemoteBranchLeasedUnderHeldLocks` transfers while holding the remote-refs lock and the push round lock,
  an exception added to `PATTERN-gitrepo-client-boundary`.
  `PATTERN-tent-exits` now names the `webster-reset` push as the one GitHub write a tent can request,
  and `PATTERN-strand-broker` and `PATTERN-lym-files` state their new exceptions.
- `fabriccli` does not import `creelcli`: `cmd/lym` installs the host merge runner.
- `ResetMoving`'s floor and the soft and mixed reset modes have no production caller yet.

## Check by hand

- **Operator step per hub.**
  Until the shipped policy is copied into the hub's directory under `tenter-git` in lym's state directory
  and approved from a host shell with `lym tenter approve`, run under `TENTER_CONFIG_DIR` naming that directory,
  every tented merge step and tented reset refuses with nothing changed, naming the copy and the approval.
- Try a tented merge task and a tented Master reset on a real hub once the policy is approved.
- Check that the tenter-driven tests ran on a capable host.
  `TestHostGit_RunsEachOperationOnTheOwnBranchUnderThePolicy` covers the host-git policy,
  and `TestSmokeTentedMergeTaskRunsItsStepsOnTheHost` a tented merge task and Master's reset end to end.
  The in-tent refusals are covered in `internal/fabriccli/roleguard_test.go`,
  and `TestMergeTree_InsideATentLeavesTheStoreUnchanged` covers `MergeTree`.
  The tenter-driven ones skip where the kernel lacks the needed Landlock ABI or `dev.tty.legacy_tiocsti` is on.
- **Host-git executors skip the destruction gate.**
  `moveOwnRef`, `resetIndexAndWorktree`, `removeMergeState`, `removeTentFile`, `writeDetachedHead`, `replaceIndex`
  and `pushOwnBranchLeased` in `internal/fabricengine/destroy.go` run outside the `pathRequest` gate.
  Each states in its doc comment the guard it meets instead;
  `PATTERN-fabric-boundary` does not name them.

## Merge danger

**Door:** one-way
**Blast radius:** fabric

The host reset can rewind a task branch on origin and hard-reset its worktree, which a revert does not undo.
