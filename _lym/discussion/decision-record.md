## Goal

Run tented merge steps and Master's reset on the host on the own branch

Takes: The record's D7 and D10 whole, and these steps of other decisions that D10 needs to land whole: D6's own-branch read from the slug alone (a `fabricengine` form of `PairTaskBranch` that skips the task worktree's HEAD read, refusing none or several), and D3's `LYM_CODE_STORE` and `LYM_WORKTREE`, set by `internal/shuttleengine/tentaccount.go` at each tented start and revival, which D10's in-tent verbs key on. The host-git policy needs no copy in tenter's test data to land here; whether tenter wants one rides on the tenter request tent-git-grants-drop carries (Open risk on D7's policy).
Delivers: D7: `fabricengine` verbs on a pair's own branch named with its old tip (commit by `write-tree`/`commit-tree` with named parents and `update-ref` compare-and-swap with `--git-dir=<common dir>`, ref move by compare-and-swap, index and worktree resets and merge-state removal in `destroy.go`, the stage against a private index copy under `lym-host` with the gitlink checks), every tent-writable file opened without following a symlink, the host-git policy `internal/tenting/hostgitpolicy/grants.yaml` with its constructor beside `tenting.ForAgent` and its refusal while missing or unapproved, `lymdirs` names `lym-host` and `tenter-git`, and creel's daemon removing leftover stage directories at its start. D10: gated kinds `fabric-merge` and `webster-reset` beside `KindWebster`, admitted by the identity record's `Name`, run by `lym loom broker-run`; plumbing-and-confined forms of `runMergeStart`, `runMergeConclude`, `runMergeReset` and `runStageResolved`, with `fabric-merge.json` checked against host-read facts; the host `webster-reset` with its leased push and own-branch `RemoteOnlyCommits`; the in-tent refusals of `lym fabric` code-store writes keyed on `LYM_CODE_STORE`; `MergeTree` into a private object directory in a tent; no fetch in `ReadParentTips` in a tent; the shed driver guide's escalation line; `PATTERN-tent-exits` and `PATTERN-lym-files`.
Exports: The own-branch `fabricengine` verbs (production callers in this part: the `fabric-merge` steps and the `webster-reset` run; `tent-git-shim-broker` adds the broker's handler as a caller). The slug-only pair branch read (callers: both gated kinds here). `strandbroker.KindFabricMerge` and `KindWebsterReset` (callers: `fabriccli` merge verbs and `webstercli` reset, in this part). The host-git confinement constructor and `lymdirs` `lym-host` and `tenter-git` names (callers: the gated runs and creel's daemon start, in this part). `LYM_CODE_STORE` and `LYM_WORKTREE` (readers: `fabriccli` and `webstercli` in-tent branches, in this part; the shim in `tent-git-shim-broker`).

## Scope

The part changes these packages:

- internal/fabricengine (about 1500 changed lines)
- internal/fabriccore (about 150 changed lines)
- internal/gitrepo (about 400 changed lines)
- internal/tenting (about 300 changed lines)
- internal/tenting/hostgitpolicy (about 110 changed lines)
- internal/lymdirs (about 25 changed lines)
- internal/strandbroker (about 250 changed lines)
- internal/loomcli (about 180 changed lines)
- internal/fabriccli (about 400 changed lines)
- internal/webstercli (about 70 changed lines)
- internal/websterengine (about 200 changed lines)
- internal/beamcli (about 30 changed lines)
- internal/shuttleengine (about 50 changed lines)
- internal/creelcli (about 40 changed lines)
- pattern (about 40 changed lines)
- contracts/stencils/shed (about 6 changed lines)

## Decisions

### D7 — Host execution

The broker's handler runs each operation through general verbs of `internal/fabricengine` that act on a pair's own branch, named with its old tip, and know nothing of creel.
They run git through `internal/gitrepo` methods over `internal/gitexec`, adding a method where the operation has none;
the destructive ones, the index and worktree resets and the removal of merge state, live in `internal/fabricengine/destroy.go`.
No host git command follows the worktree's HEAD or reads its in-progress state:

- a commit writes a tree from the worktree's index, makes a commit whose sole parent is the own branch's tip the facts read, and moves the own branch's ref by compare-and-swap from that tip;
- a ref-moving reset moves the own branch's ref by compare-and-swap from the tip the facts read;
  `--soft` stops there, `--mixed` then resets the index from the target tree, and `--hard` the index and the worktree;
- a reset that moves no ref resets nothing for `--soft`, the index for `--mixed`, and the index and the worktree for `--hard`, from the target tree,
  and, while HEAD is detached, writes HEAD to the target (D6);
- a `--mixed` or `--hard` reset of either kind also removes the merge state git's reset removes from the worktree's admin dir:
  `MERGE_HEAD`, `MERGE_MSG`, `MERGE_MODE`, `MERGE_RR`, `AUTO_MERGE`, `SQUASH_MSG`, `CHERRY_PICK_HEAD` and `REVERT_HEAD`,
  so a later `lym fabric merge --continue` finds no merge to conclude;
- a stage runs `git add` from the worktree root with the request's pathspecs after `--`, against a private copy of the worktree's index:
  the host takes the worktree's `index.lock` by creating it exclusively, opens `index` without following a symlink, refuses anything but a regular file,
  and copies it into a private directory made for the stage under the host-private directory below, which holds the copy and the lock git takes beside it;
  it refuses when the copy holds a gitlink under the stage's pathspecs;
  it runs the add against the copy, refuses and drops the copy when it then holds a gitlink under those pathspecs,
  and otherwise writes the copy into `index.lock` through the descriptor it created and renames it over the index, releasing the lock on every path.

The host-private directory is `lym-host` (new, named in `internal/lymdirs`), under lym's per-user state directory, which the start check already refuses a tent able to write (`tentGuards` probes that directory).
The shipped policy grants that directory `[read]` (`grants.yaml`, `lym-state`), so a tent can read a stage's index copy there:
a copy of the index the session already writes, since the host opens `index` without following a symlink and takes a regular file only.
The per-stage directories sit there rather than under `lymtemp`, whose run dirs lie under the tent-writable `lym_temp` grant;
`PATTERN-lym-files` gains that exception (`## PATTERN changes`).
They lie in one directory per hub under `lym-host`, named by the hub's anchor hash as `tenter-git`'s are;
the host removes a stage's directory on every path it returns by, and the daemon removes every stage directory left in its hub's directory at its start, before it serves a request.
Every tent-writable path the daemon or a gated run (D10) reads or writes outside the confinement,
such as the admin dir's `index`, `HEAD` and merge state files, `fabric-merge.json` and webster's files under the worktree's `_lym/webster`,
is opened from its directory, which the host opens by the path it resolved itself, without following a symlink below that directory;
anything but a regular file refuses, and a file the host writes there is written beside its target and renamed into place.

Immediately before a ref-moving reset's swap, the host tries, without waiting, the code store's push round lock and then its remote-refs lock (`gitrepo`'s `HoldRemoteRefs`).
`gitrepo` keeps the round lock inside its push round (`internal/gitrepo/pushround.go`), so a new `gitrepo` method takes it for a caller other than a push.
A held lock refuses the reset with nothing changed, naming a retry as the way forward.
Once both are taken, no push lym makes through `gitrepo` transfers, and the host reads the floor again: D6's floor and origin's tip for the branch, read with `ListRemote`.
It refuses with nothing changed when the target does not contain both.
When origin holds no branch of that name, or the hub's push skip is set, D6's floor alone counts;
a failed read of origin refuses, naming a retry and, while origin stays unreachable, the operator's reset from a host shell.
Each ref move writes its reflog entry with the broker's mark in its message.
A ref that moved since the facts were read fails the swap, and the operation answers non-zero with nothing changed.
Every host git child takes lym's hooks directory and has the program-running keys overridden, as for every git lym runs.
Each ref move and each commit object is made outside the confinement, by plumbing that touches no worktree path:
`commit-tree` with its parents named, and `update-ref` with the own branch's full ref name, the new value and the old one.
Every unconfined ref update, the gated kinds' included, runs with the common dir as git dir (`--git-dir=<common dir>`),
so HEAD is the main worktree's and git writes no reflog in the caller's admin dir, where it would follow a symlink the tent planted.
The detached-HEAD write of D6 is a host file write under the no-follow rule above, never a git ref update.
Every host git child that reads or writes the worktree or its index, such as `write-tree`, `add`, `read-tree` and `update-index`,
runs under a tenter confinement from a second shipped policy, `internal/tenting/hostgitpolicy/grants.yaml` (new).
Its placeholders are `worktree`, `git_dir`, `git_common_dir` and `stage_dir` (new), which a new constructor beside `tenting.ForAgent` fills;
`stage_dir` names the stage's private directory, and for any other operation an empty private directory made for it the same way.
It grants `[read, write]` on the worktree root, its own admin dir, the code store's `objects` and `stage_dir`, `[read]` on the rest of the common dir, and the read grants git needs to start;
it grants no write on the code store's `refs` or `logs`, which no confined child writes, since the broker refuses every operation in the prime, whose admin dir is the common dir (D6).
Its `read_only` section pins what the agent policy pins of the admin dir and the worktree:
`${git_dir}/commondir` (`missing: skip`), `${worktree}/.git` (`type: file`) and `${git_dir}/config.worktree` (`missing: forbid`),
so no child redirects the common dir that later unconfined git reads.
Its `env` section keeps `PATH`, `HOME`, `USER`, `LOGNAME`, `LANG`, `LC_*`, `TZ` and `XDG_CONFIG_HOME`, so git finds the operator's config and identity,
and `GIT_INDEX_FILE` and `GIT_OPTIONAL_LOCKS`, which lym hands a child; it sets none.
Its `network` section is `access: none` with `local_tcp: deny`: no confined child reaches a remote, since pushes and reads of origin run outside it and touch no worktree.
tenter refuses a grants file without its `env` and `network` sections (tenter README, Grants file and Refusals, at the version `go.mod` requires).
One policy serves every operation, so a reset's children may write the code store's objects as a stage's do.
Its config directory is one directory per hub under `tenter-git` (new, named in `internal/lymdirs`) in lym's per-user state directory, named by the hub's anchor hash as reed's per-anchor directories are.
The tent reads that directory and writes neither it nor its parent, so no tented session can delete it or put a link to another approved directory in its place, which tenter would follow (tenter README, Config directory).
The operator copies the shipped policy there and approves it from a host shell with `lym tenter approve` under `TENTER_CONFIG_DIR` naming it, as D8's policy is approved.
tenter refuses a start under a config directory not approved, so while the policy is missing or unapproved the broker refuses each operation with nothing changed,
naming the way forward: copy the shipped policy into that directory and approve it (`tenting.Confinement.ApproveLine`) from a host shell.
The commit's identity is the operator's git config, which the tented session's own commits read today.
The agent's environment is not carried, and no hook of the repository runs on the host.
The daemon logs one line per operation served, naming the caller, the operation and the outcome.

Rationale: the worktree's admin dir stays writable to the tent (D8), so HEAD, `MERGE_HEAD` and the like can change between the check and the run; naming the ref and its old value closes that gap.
The tent writes the index too, so the host checks and writes a copy it alone holds, in a directory the tent cannot write; a gitlink planted after the check never reaches the add.
The tent can replace any file it writes with a symlink, so the unconfined host follows none, and copies no file it did not choose to where the tent reads it.
git opens a reflog for appending without refusing a symlink, so an unconfined ref update with the caller's admin dir as git dir would append to any file the tent pointed `logs/HEAD` at,
the code store's `config` or `packed-refs` included; that is read from git's files ref backend, not run, and the host-execution criterion pins it.
Landlock refuses a write under a `[read]` grant, so the ref moves run outside the confinement, where they touch no worktree path the tent could swap.
The background pusher can advance the floor between the facts and the swap.
A push transfers outside the remote-refs lock and writes the tracking ref under it only afterwards (`internal/gitrepo/doc.go`), so the tracking ref can lag origin:
holding the round lock stops a transfer, and reading origin's tip covers a push that landed before the lock was taken and has not yet written its tracking ref.
A push made outside `gitrepo`, such as an operator's `git push` from a host shell, is not held back; the read of origin's tip catches one that landed before it.
tenter's freeze is no guard here: it holds a start only under a policy with a `git_check` section, which the shipped policy lacks.

Bound: the tent writes the worktree while the host's add and checkout run in it, and can swap a directory for a symlink between git's leading-path check and its use.
The confinement holds such a swap to paths the tent can already read, and to writes inside the worktree and its admin dir:
a stage can read a file of the common dir into a blob, and nothing outside the worktree, its admin dir, the common dir and the stage's private directory is read or written.
On a host without tenter's `namespaces` layer nothing under `read_only` is mounted (tenter README, Read-only paths),
so there a child can write the admin dir's `commondir` and `config.worktree` and the worktree's `.git`.
The worktree's `logs/HEAD` gets no entry for a brokered commit or ref-moving reset, so `git reflog` and `HEAD@{n}` there miss them;
`<branch>@{n}` and `git reflog <branch>` read the branch's reflog in the common dir, which holds each.
Any program a host git child runs inherits the confinement, its write on the code store's objects included:
a filter an embedded repository's config names could write or delete objects there, so D6's refusal and the checks of the index copy are what keep a stage from reaching one.
Such a program moves no ref, and under tenter's `namespaces` layer reaches no network;
without that layer it makes no TCP connection, while UDP stays open (tenter README, Requirements).
A code store that tracks a submodule refuses a tented stage whose pathspecs reach it, `-A`, `-u` and `commit -a` over the whole tree included;
the way forward is to stage the other paths by name.

### D10 — lym's own code-store writes inside a tent

A lym verb that writes the code store either refuses inside a tent, before any code-store write, naming the host shell,
reaches the host through the broker, or does its work without writing the code store.
The search behind this rule starts from `internal/gitrepo`'s methods that write a common dir's objects, refs or logs and traces each caller to the verbs that reach it;
the support log's Turn 4 records it and its result.
The in-tent flows it found that write the code store are decided as follows.

- A merge task's writer, as the task body `lym beam merge-parent` files instructs (`internal/beamcli/mergeparent.go`),
  runs `lym fabric merge-in`, `merge-stage`, `merge --continue` and `merge --abort` in its worktree.
  Inside a tent, when the common dir the verb acts on is `LYM_CODE_STORE`, each of them asks the broker for a run of a new gated kind, `fabric-merge`, carrying the step and, for `merge-stage`, the paths;
  in any other repository they run in-process, so a hardener's merges in its sandbox hubs still run.
  The host runner runs the step in the caller's worktree, placed as D6 places a caller; the verb waits for that run and prints its result.
  The broker admits a `fabric-merge` request only when the `Name` of the caller's identity record is a merge task's writer by `darnengine.IsMergeTaskWriter`,
  as the role guard admits the merge verbs in-process today (`internal/fabriccli/roleguard.go:373`); any other caller refuses.
  `merge-in` takes no branch from the caller: the host merges the branch `lym beam merge-parent` merges,
  the parent branch in the origin record of the beam that the task's own origin record names as its parent.
- Master runs `lym webster reset --to report-head --batch <NN>` inside its run.
  Inside a tent that reset asks for a run of a new gated kind, `webster-reset`, carrying the batch number alone, which the host runner runs in the caller's worktree;
  the verb waits for that run and prints its result, so a refusal on the host reaches Master as the reset's own refusal.
  The broker admits a `webster-reset` request only when the `Name` of the caller's identity record is the worktree's Master strand, `<shortname>:<slug>:webster`:
  the role `websterengine.MerriamStrandRole` and the worktree's slug (`internal/websterengine/roles.go`);
  any other caller refuses, naming Master as the session that runs the reset and the operator's reset from a host shell.
  The in-tent branch asks the broker before it takes `websterengine.AcquireStateMutation` (`internal/webstercli/reset.go`'s `RunE`) or any other webster lock,
  and reads and writes no webster state itself: the host run takes the lease, and `internal/runplan/state.go` allows no unbounded or poll-length wait under it.
  Every other reset target refuses inside a tent.
- Master's `lym webster record-batch`, `recover-batch`, `recheck` and `accept-audit` judge a merge through `reconcileReportHead` or `reconcileHead`,
  which reach `gitrepo.Repo.MergeTree` (`internal/websterengine/gitwrap.go:202`), and the orch's `lym beam merge-parent` judges conflicts through `MergeTree` too (`internal/fabricengine/parenttips.go`).
  `git merge-tree --write-tree` writes the trees it computes into the object store.
  Inside a tent, `MergeTree` runs against a private object directory under the session's TMPDIR, with the code store's objects as an alternate, so its trees land there.
  `gitrepo.Repo.runCheckedEnv` (`internal/gitrepo/gitrepo.go`) passes extra variables to `gitexec.RunWithEnv`,
  whose child environment appends them after dropping only `GIT_DIR`, `GIT_WORK_TREE` and `GIT_OPTIONAL_LOCKS`, so one call carries both variables.
- The orch's `lym beam ready` and `lym beam merge-parent` fetch the beam's parent branch (`ReadParentTips`, `internal/fabricengine/parenttips.go`) before any tent check.
  Inside a tent that read takes no fetch and judges on the tracking refs as they stand, as it does today when the hub's push skip is set.
- The orch's `lym fabric add` and a darn writer's bench-pair `lym fabric add`, `remove` and detached `push` (`internal/fabriccli/roleguard.go:343-345`) create or remove worktrees and branches.
  Inside a tent they refuse, naming the host shell.

Every other `lym fabric` verb that writes the code store, under `internal/fabriccli/`, refuses inside a tent when the common dir of the repository it acts on is `LYM_CODE_STORE`, whatever the role,
the orch's included, so a hardener round's verbs in its sandbox hubs under `.lym/harden-sandbox` (`internal/fabriccli/roleguard.go:376-378`) still run.

Both gated kinds act on the own branch D6 reads from the slug, never on a branch taken from HEAD, `CurrentBranch` or `MERGE_HEAD`.
The fabric code those verbs run in-process today follows HEAD:
webster's reset reads the branch from HEAD (`resolvePairWarpCheckout` and `updateRemoteBranch` in `internal/fabricengine/destroy.go`) and runs `git reset --hard`,
and the merge steps run `git merge`, `git commit` and `git reset --hard` (`internal/gitrepo/merge.go`, `internal/fabriccore/mergeflow.go`).
The tent can rewrite HEAD during a run, so a HEAD check before it bounds nothing.
Each kind runs instead through `fabricengine` verbs that name the own branch and its old tip, split as D7 splits its operations:
ref moves and commits by plumbing outside the confinement, index and worktree writes under it.

Each `fabric-merge` step runs fabric's existing flow for its verb in `internal/fabriccore/mergeflow.go`,
`MergeInRule`, `MergeStageResolvedRule`, `MergeContinueRule` or `MergeAbortRule`, with every refusal that flow gives:
`merge-in` refuses a tracked-dirty tree, a merge in progress and merge state fabric did not start;
`merge-stage` refuses a path no side lists as conflicted;
`merge --continue` refuses while a conflict stands and when the admin dir no longer holds the recorded `MERGE_HEAD` (`JudgeRecordedMergeGone`),
while the conclusion's second parent still comes from the checked record.
The facts `internal/fabricengine/merge.go` reads from HEAD today, `readStarts`, `readUpToDate` and `readHeads`, read the own branch by name.
Only the action runners that follow HEAD or write the worktree's index, `runMergeStart`, `runMergeConclude`, `runMergeReset` and the code side of `runStageResolved`, get plumbing-and-confined forms;
any new rule those forms need lives in `fabriccore` with tier-0 rows.

- `runMergeStart`: when the source descends from the own tip, the index and the worktree move from the own tip's tree to the source's first,
  refusing as git's merge does when that would overwrite an uncommitted change, and then the own branch moves to the source by compare-and-swap;
  a failed swap moves the index and the worktree back to the own tip's tree.
  Otherwise the host computes the merge with `git merge-tree --write-tree` of the own tip and the source, writes the result tree into the index and the worktree,
  and through `git update-index --index-info` removes each conflicted path's entry with a mode-0 line, then adds its stages from merge-tree's conflicted file info;
  it writes `MERGE_HEAD`, `MERGE_MSG` and `MERGE_MODE` into the admin dir, and no ref moves.
  On git 2.53.0 the result tree holds each conflicted file with its markers, and the conflicted file info is in the `<mode> <object> <stage>\t<path>` form `--index-info` reads,
  which adds stages beside a stage-0 entry it does not remove;
  the host-execution criterion pins a conflicted merge's stages, markers and `MERGE_HEAD`.
  `MergeInRule` then concludes a clean result in the same run, as it concludes a clean staged merge today; a conflicted one waits for `merge --continue`.
- `merge-stage` stages as D7's stage does, with D5's bound on its paths.
- `runMergeConclude` writes the tree from the index, makes the commit with the own tip and the checked `warp_source` as parents,
  moves the own branch by compare-and-swap from that tip, and removes the merge state.
- `runMergeReset` resets the index and the worktree to its target and removes the merge state; no ref moves.
  An abort's target is the checked `warp_start`, and `merge-in`'s undo of a failed start takes the start its flow read.

The records side of a merge runs as fabric runs it today: the tent can already write the records store's refs (D11), so a host run there grants it nothing.
The merge record, `fabric-merge.json` (`internal/fabricengine/mergestate.go`), lives in the records worktree's own git dir, which D8 and D11 leave writable to the tent,
so before acting the host checks each commit it reads from that record against facts it reads itself, and anything else refuses, naming the rule:

- abort's restore target, the record's `warp_start`, must equal the own branch's tip, and the abort then moves no ref.
  A legitimate abort's target is that tip: a fast-forwarded `merge-in` deletes its record in the same run (`internal/fabriccore/mergeflow.go`),
  and fabric's abort refuses once a staged or conflicted side's head has left its start (`ConcludeMayHaveLanded`, `internal/fabriccore/merge.go`).
- the conclusion's second parent, the record's `warp_source`, must be the tip of the parent branch `merge-in` merges, read on the host, or an ancestor of it, and is never read from `MERGE_HEAD`.

A `webster-reset` run moves the own branch to the batch report's `head_sha`, on origin first by a leased push of that branch's ref and then locally by compare-and-swap,
and resets the index and the worktree to it.
Before the push the host reads origin's tip for the own branch, read by name, and refuses when origin's branch holds commits the own branch's tip lacks,
naming them, as `moveRemoteTaskBranch` refuses today; the push leases on the origin tip it read.
That refusal's way forward is the operator's, from a host shell: a `git merge --strategy ours` of origin's branch in the worktree, unless those commits may be another session's,
and then `lym webster reset --to report-head`; never the in-worktree merge, which the shim refuses.
`Fabric.RemoteOnlyCommits` reads the branch and the tip from HEAD (`internal/fabricengine/remoteonly.go`), so the run uses a form that names the own branch.
The report head comes from files the tent writes: the report a tented fork wrote, read by `reportHeadSHA` (`internal/websterengine/reset.go`),
checked against the batch start in `state.json` under the worktree's `_lym/webster` (`websterengine.Dir`).
The host refuses unless HEAD is a symbolic ref to the own branch when it plans the reset, naming `git switch` to the own branch as the way forward.
`PlanReset` already refuses a target that is not an ancestor of HEAD (`internal/websterengine/reset.go`),
so while HEAD stays on the own branch every legitimate report head it admits is an ancestor of the own tip.
`PlanReset` reads HEAD again, which the tent can move after the check,
so the host then refuses a target that is not an ancestor of the own branch's tip, read by the branch's ref name,
and the compare-and-swap from that tip refuses when the branch moved meanwhile.
Any other refusal names the operator's `lym webster reset --to report-head` from a host shell as the way forward.
It is the one host run that may rewind below the pushed tip, as `lym webster reset` does outside a tent today,
and its push is the one push a tent requests, and the one that can rewind origin's branch, which `PATTERN-tent-exits`'s change in `## PATTERN changes` names.

Rationale: after D8 those verbs would fail on a permission error midway; a refusal before any git call names the way forward instead.
A refusal of the merge steps would stop every merge task, and one of Master's reset would end its run stuck, so both reach the host.
A refusal keyed on the code store rather than the tent mark alone leaves the sandbox hubs a hardener drives in its tent working.
Plumbing on a named ref keeps a rewritten HEAD from steering a host run to another branch, and keeps every ref write outside the confinement, which grants none.
Gated kinds run in the host runner, not in the daemon, so the daemon itself touches no records store.

Bound: a tented Master, or a subagent of its session, can steer a `webster-reset` to any ancestor of its own branch's tip, below the pushed tip and on origin too; no gated run moves another branch.
Only the worktree's Master asks for a `webster-reset`, and only a merge task's writer for a `fabric-merge`,
so a tented shed driver's repair verbs refuse: its guide prescribes `lym fabric remove`, `cleanup --apply` and a mid-run `merge-in` (`contracts/stencils/shed/shed-template-driver-guide.md`).
The guide gains the line that inside a tent such a repair escalates, as one no `lym` verb can repair does, and the operator runs it from a host shell.
A tented orch cannot run a `lym fabric` verb that writes the code store, and a tented darn writer cannot add or remove bench pairs; the operator does that from a host shell.
A tented `lym beam ready` or `merge-parent` judges on tracking refs as old as the last fetch outside the tent.

### Added after Discussion (parent, 2026-12-13): This part makes the strand-broker pattern change for fabric-merge

Decision: tent-git-host-runs lands before tent-git-shim-broker and is the first to send caller text through the broker, so it changes PATTERN-strand-broker's line 'No request carries caller text...' to allow caller text only where a request's kind states it: the fabric-merge kind's step and merge-stage's paths, which the handler checks against host-read facts before acting. tent-git-shim-broker extends the same line for the git request.

Rationale: The pattern must hold at every landing; this part's landing is the first that breaks the old line.

### Added after Discussion (parent, 2026-12-13): Wrapped host-git runs stay under the freeze

Decision: Card 2's RunWrapped runs its git child under lym tenter freeze, as every other local git child that takes lym's hooks does; PATTERN-gitrepo-client-boundary keeps its entry unchanged, and the card states how the freeze wraps the tenter run.

Rationale: The host runner runs git on behalf of a tented agent, the case the freeze guards: an exemption would let a tampered hook run on the host. Keeping the entry also keeps this part's pattern changes to the declared ones (F5).

### Added after Discussion (parent, 2026-12-13): ResetMoving takes its floor from the caller

Decision: ResetMoving takes the floor from its caller. webster-reset passes none, and with no floor the origin-tip containment check refuses nothing; D7's host re-read of the floor and origin's tip applies only where a caller passes a floor.

Rationale: Recorded from the parent's earlier answer to Plan-Write (#7821): webster-reset rewinds Master's own branch, where no floor exists, and refusing it would break the reset (F10.1).

### Added after Discussion (parent, 2026-12-13): The host runner logs each operation

Decision: lym loom broker-run, the host runner, writes the one log line per operation served, in place of the daemon.

Rationale: The runner is where each operation's outcome is known; the daemon only routes the request, so a line there would miss the result (F10.2).

### Added after Discussion (parent, 2026-12-13): Host git writes no reflog and follows no planted link

Decision: Every host git run for a tented session passes -c core.logAllRefUpdates=false and writes no reflog, in the code store and the records store. A git file the run still writes inside a path the tent can write must be created exclusively (lock files) or refused when lstat finds a link; any write left that can follow a planted link is named in D7 as a bound with its reason.

Rationale: A reflog append through a planted link appends to any file the user owns, such as a shell rc file, which is an escape from the tent. Dropping reflogs closes that without a new confined design (F19 part 3, option 1 narrowed); D8's grant drop lands after this part, so it cannot cover the code store here.

## Constraints

- `PATTERN-strand-broker`: the broker places the caller by credentials and identity record, never by a name it sends; D5's git request and D10's `fabric-merge` kind carry caller text, which the entry's change in `## PATTERN changes` states.
- `PATTERN-gitrepo-client-boundary`: the host runs git only through `gitexec` and `gitrepo`; lym never runs `git add -f`, which is why D4 refuses `add -f`.
  The shim is lym code that passes the agent's own git through and runs the commit hooks inside the tent, an exception the entry's change in `## PATTERN changes` states.
- `PATTERN-tent-exits`: the github route allows no `git-receive-pack`, so a push from a tent fails today; D4's refusal of `push` changes no exit.
  D10's `webster-reset` has the host push the caller's own branch on a tent's request, the one push a tent requests and the one that can rewind origin's branch, which the entry's change in `## PATTERN changes` states.
- `PATTERN-lym-files`: `lym-host` lies under lym's per-user state directory, and D7's per-stage directories there are an exception to temp via `lymtemp`, which the entry's change in `## PATTERN changes` states.
- `PATTERN-refusal-way-forward`: every shim, broker and `lym fabric` refusal names its way forward.
- `PATTERN-fabric-boundary`: running git on the code store stays in `internal/fabricengine`, in-process:
  the broker's handler and the gated runs call its general verbs on a pair's own branch, with the destructive primitives in `destroy.go`;
  the daemon touches no records store, and fabric gains no knowledge of creel.
- tenter at the pinned version (`v0.3.1-0.20261213122609-6fcfd55c1e04`): a grant's access is a Landlock allow-list of `read`, `write`, `exec`, `ioctl` and `connect`, so dropping a grant takes its writes away; `read_only` mounts need the namespaces layer, so D8 drops grants rather than mounting, and the host-git policy's pins (D7) hold only on a host with that layer.
- git 2.53.0 on the host: a linked worktree keeps HEAD, the index and its own reflog in its admin dir under `<common>/worktrees/<name>`, and writes the common dir's `objects`, `refs` and `logs` on a commit, a stage of new content and a ref-moving reset (the shipped policy's comment on its git grants states the same).

## Auto-mode assumptions

- Code runs get the grants without the shim (D1).
- `stash` is refused in the code store, since `refs/stash` is shared by every worktree of the store (D4).
- `fetch` and `pull` are refused in the code store (D4).
- The shim runs the gating commit hooks inside the tent (D4).
- `commit -a` is a brokered stage, then the hooks, then the commit (D4).
- The prime refuses every brokered operation, having no recorded branch and the common dir as its git dir (D6).
- The host's worktree-touching git runs under a tenter confinement (D7).
- Merge-task steps and Master's report-head reset run on the host as new gated kinds (D10).
- A tented `lym fabric add`, from the orch or a darn writer's bench, refuses rather than reaching the host (D10).
- A tented `MergeTree` writes into a private object directory rather than reaching the host (D10).
- One host-git policy serves every brokered operation, a reset's write on the code store's objects included (D7).
- Ref moves and commits run by plumbing outside the host-git confinement, which confines only index and worktree writes (D7, D10).
- The host-git policy's config directory sits in lym's per-user state directory, and the stage's index copy in the host-private directory `lym-host` under it, which the tent reads and does not write (D7).
- The start check refuses an old approved policy rather than warning (D9).
- The records store goes to a note (D11).

## Open risks

- D10 refuses a tented orch's `lym fabric` code-store writes, `add` among them, and a darn writer's bench pairs; if the `lyt` trial needs either from a tent, the parent decides whether to route them before the landing.

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - host-git-executors-skip-destruction-gate (class consistency, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- A tier-1 tenter-driven test of the host-git policy: a stage succeeds under it with its index copy and lock in the stage's private directory, a child under it cannot write the admin dir's `commondir`, and an operation under a missing or unapproved host-git policy refuses with nothing changed, naming the copy and the approval (D7).
- A tier-2 end-to-end test of a tented merge task: `lym fabric merge-in`, `merge-stage` and `merge --continue` land a two-parent merge commit on the task's branch through the `fabric-merge` gated kind, and `lym webster reset --to report-head` from a tented strand runs as a `webster-reset` run;
  a `merge --abort` after the tent rewrote the record's `warp_start` to an older commit refuses with the branch unchanged, and a `fabric-merge` request from a session that is not a merge task's writer refuses;
  a fast-forward `merge-in`, a concluded merge, an abort and a `webster-reset` each succeed with the host-git policy in force;
  a clean non-fast-forward `merge-in` lands a two-parent commit in the same run;
  after a tented `reset --hard` during a conflicted merge, a tented `merge --continue` makes no commit;
  a `webster-reset` while origin's branch holds a commit the own branch lacks refuses with origin and the branch unchanged;
  a conflicted `merge-in` leaves the conflicted paths' stages in the index, their markers in the worktree and `MERGE_HEAD` naming the source;
  with the worktree's HEAD pointed at another task's branch during a run, neither kind moves that branch;
  and a `webster-reset` request from a session other than the worktree's Master refuses (D10).
- A tented `lym fabric remove` refuses before any git call, naming the host shell; the broad test of the in-tent refusals holds it (D10).
- A tented `MergeTree` of two diverged commits returns a tree and leaves the code store's object files unchanged (D10).
- Review: each in-tent flow D10's search found refuses inside a tent before a code-store write, routes it to the host, or writes none, as D10 decides it,
  and `contracts/stencils/shed/shed-template-driver-guide.md` states that inside a tent its code-store repairs escalate to the operator's host shell (D10).
- Review: `pattern/PATTERN-tent-exits.md`'s GitHub writes section names the one exception, the host's leased `webster-reset` push of the caller's own branch, and its refusal when origin's branch holds commits that branch lacks (D10).
- Review: `pattern/PATTERN-lym-files.md` places `lym-host` under the per-user lym state directory, and its Temp root section names the host's per-stage directories there as the exception to `lymtemp`, since the run dirs lie under the tent-writable `lym_temp` grant, and states that the daemon removes its hub's leftover stage directories at its start (D7).

## PATTERN changes

- `PATTERN-tent-exits` — changes: Reaching outside from a tent: network only via tenter's proxy, routes holding credentials; no lym credential readable but one an older lym writes mid-session; Slack within creel's daily budget, no mail to untented strands; no GitHub write but the host's `webster-reset` push. (test)
- `PATTERN-lym-files` — changes: Placing a file, temp dir, lock or link: tracked under `_lym`; cache under `.lym`; machine-wide and session-unreachable worktree state under the user state dir; named only by `lymdirs`; temp via `lymtemp` bar host stage dirs in `lym-host`; locks via `lock`, links via `fslink`. (test)
- `PATTERN-strand-broker` — changes: No request carries a key, a command line, an argv or an environment, or caller text bar what its kind states: fabric-merge's step and merge-stage's paths, checked against facts read on the host. None starts an orchestrator. — added after Discussion (parent, 2026-12-13)

## Rulings

<!-- lym:ruling arbiter-r1-b52338 -->
- Ruled by arbiter on 2026-12-14, on finding F4, at round 1 at Code-Bouncer of run tent-git-host-runs: Keep moveOwnRef, resetIndexAndWorktree, removeMergeState, removeTentFile, writeDetachedHead, replaceIndex and pushOwnBranchLeased in destroy.go, outside the pathRequest gate, as the base already leaves updateLocalRef, readHeadIntoIndex, writeIndexToWorktree and switchWorktree. The fixer states in each one's doc comment the guard it meets in place of the gate (compare-and-swap from the read tip, lease, no-follow access below a host-resolved directory, exclusive index lock, confined handle), and changes no pattern file.
  Follow-up work outside the run, filed as the board note tent-git-host-ru-followup-b52338 (Name the ungated executors in PATTERN-fabric-boundary).
<!-- /lym:ruling arbiter-r1-b52338 -->
