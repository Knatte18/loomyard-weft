---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    carries: F1
    location: _lym/discussion/decision-record.md:319
    summary: "D10's gated kinds still have false bounds. Both run fabric code that follows HEAD, which the tent writes, so a tented session can make the host move another task's branch, on origin too. webster-reset admits any caller, and D10 leaves its report-head question unverified although the code answers it."
    fix: "In D10: (1) Require both gated kinds to move only the own branch D6 reads from the slug, by compare-and-swap, and never to take a branch from HEAD, `CurrentBranch` or MERGE_HEAD. A HEAD check before the run is not enough, since the tent can rewrite HEAD during it. Say how: ref moves and commits by plumbing with the named ref and its old value, or porcelain under a host-private admin dir the tent cannot write (unverified which covers a conflicted merge; settle it and record the evidence). Today webster-reset takes the branch from HEAD (internal/fabricengine/destroy.go:620-634, 1905-1909) and runs `git reset --hard` (destroy.go:2869); merge-in, conclude and abort run `git merge`, `git commit` and `git reset --hard` (internal/gitrepo/merge.go:56-61, 138-144; internal/fabriccore/mergeflow.go:445). (2) State the webster-reset admission: the broker admits it only when the caller's identity record `Name` is that worktree's webster Master (unverified which role string or helper identifies Master), and refuses any other caller; add that row to the merge criterion. (3) State the bound after (1) and (2). The parent branch webster-reset refuses comes from the origin record, which the tent writes, so it bounds nothing. (4) Replace `Unverified: that every legitimate report head passes that check` with the answer: `PlanReset` already refuses a target that is not an ancestor of HEAD (internal/websterengine/reset.go:215-229), so with HEAD on the own branch every head it admits passes."
  - id: F2
    severity: MEDIUM
    class: design
    carries: F2
    location: _lym/discussion/decision-record.md:283
    summary: "D10's writer handling keeps three gaps: the four merge verbs go to the broker on the tent mark alone, so a hardener's sandbox-hub merge breaks; `lym fabric commit` is treated as a code-store writer although it writes only records; and the search behind the rule is still partial."
    fix: "In D10: (1) State that the merge verbs ask the broker only when the common dir they act on is `LYM_CODE_STORE`, and otherwise run in-process, so a sandbox hub's verbs still run. (2) Delete the acceptance bullet that a tented `lym fabric commit` refuses, and drop it from Turn 4's list of code-store writers: the verb commits `ScopedPathspec` over the routing names (internal/fabriccli/weft_verbs.go:108-113,216), which classifies to the records side alone. Name another code-store verb, such as `lym fabric remove`, for the refusal test. (3) In the support log's Turn 4, add `StageResolved` and `StageTrackedChanges` to the object-writing entry points, and replace the `git spawned through gitexec outside gitrepo` unverified item with its result: internal/fabricengine/destroy.go and housekeeping.go write code-store refs and worktrees that way. (4) Add to D10's bound that a tented driver's repair verbs refuse: the driver guide prescribes `lym fabric remove`, `cleanup --apply` and a mid-run `merge-in` (contracts/stencils/shed/shed-template-driver-guide.md:27-35)."
  - id: F3
    severity: MEDIUM
    class: design
    carries: F5
    location: _lym/discussion/decision-record.md:228
    summary: "D7's host-git policy is still not one tenter loads: it names placeholders and grants only, and tenter refuses a grants file without its `env` and `network` sections. No network bound is stated for programs a host git child runs."
    fix: "In D7, state the policy's `env` section (the names kept and set) and its `network` section, `access: none` with `local_tcp: deny` unless a named program needs more, and add the network limit to D7's bound. Source: tenter README, grants file Refusals, at the version go.mod pins."
  - id: F4
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md:326
    summary: "D10 runs the gated kinds' worktree git under D7's confinement, which grants no write on the code store's `refs/` or `logs/`, so `git merge`, `git commit` and `git reset --hard` cannot update the branch there and both kinds fail."
    fix: "Decide in D7 and D10 where the gated kinds' ref updates happen: either move every ref outside the confinement by compare-and-swap and confine only index and worktree operations, or give these kinds a second host-git policy granting `refs` and `logs`, and state what a filter run under it can then move. Add to the merge criterion that a fast-forward `merge-in`, a concluded merge, an abort and a webster-reset each succeed with the host-git policy in force."
  - id: F5
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md:211
    summary: "D7's unconfined daemon copies the tent-writable index into a directory under lym's per-user state directory, which the agent policy grants the tent to read. A symlink planted as `index` therefore copies any file the operator can read to where the tent reads it."
    fix: "In D7: (1) The daemon opens `index` without following a symlink, refuses anything but a regular file, and writes `index.lock` only through the descriptor it created exclusively, then renames. (2) `stage_dir` lies where no agent grant reads: the shipped policy grants `~/.local/state/lym` `[read]` (grants.yaml `lym-state`), so place it outside that tree and name the directory in internal/lymdirs. (3) State the same no-follow rule for every tent-writable path the daemon or a gated run reads or writes unconfined, such as the admin dir's files and `fabric-merge.json`. Add a host-execution row: with `index` replaced by a symlink to a marker file, the stage refuses and no copy of the marker exists."
  - id: F6
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md:232
    summary: "The host-git policy directory `_tenter-git/` lies in Bolt, which the tent writes. tenter mounts only the running start's own config directory read-only, so a tented session can delete it, stopping every brokered operation, or replace it with a link to any other approved config directory, under which host git then runs."
    fix: "In D7, put the host-git config directory outside every agent write grant, for example per hub under lym's per-user state directory (the tent reads it, never writes it), named in internal/lymdirs and approved there with `lym tenter approve` under `TENTER_CONFIG_DIR`. Add it to D9's write probe. Evidence: tenter README, Config directory: a program that can write the directory's parent can put a link to another approved directory in its place, and the next start follows it."
  - id: F7
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md:208
    summary: "The host's `--mixed` and `--hard` reset leaves MERGE_HEAD in place, where git removes it. In a merge task, `git reset --hard` and then `lym fabric merge --continue` lands a two-parent commit with HEAD's tree, silently dropping every parent change."
    fix: "In D7, state that a brokered `--mixed` or `--hard` reset also removes the worktree admin dir's MERGE_HEAD, MERGE_MSG, MERGE_MODE, CHERRY_PICK_HEAD and REVERT_HEAD, as git's reset does, and that `--soft` refuses while a merge is in progress or the index is unmerged. Add a host-execution row: after a conflicted merge, a brokered `reset --hard` leaves no MERGE_HEAD, and a following `merge --continue` makes no commit."
  - id: F8
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md:301
    summary: "D10 leaves to Plan whether gitrepo can hand one git call `GIT_OBJECT_DIRECTORY` and `GIT_ALTERNATE_OBJECT_DIRECTORIES`, a fact the in-tent MergeTree route rests on. The code answers it."
    fix: "Replace the `Unverified:` sentence with the answer: `gitrepo.Repo.runCheckedEnv` (internal/gitrepo/gitrepo.go:105) passes extra variables to `gitexec.RunWithEnv`, whose child environment appends them after dropping only `GIT_DIR`, `GIT_WORK_TREE` and `GIT_OPTIONAL_LOCKS`. Add an acceptance bullet that pins git's behaviour: a tented `MergeTree` of two diverged commits returns a tree and leaves the code store's object files unchanged."
  - id: F9
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md:202
    summary: "D7 has creel's daemon run mutating git on the code store through gitrepo, outside fabricengine. PATTERN-fabric-boundary allows running git on warp only in `internal/fabricengine`, and the task declares no change to it."
    fix: "In D7 and the Constraints bullet on PATTERN-fabric-boundary: put the stage, commit and reset operations in internal/fabricengine as general verbs on a pair's own branch, called by the broker handler, with destructive primitives in destroy.go as the entry requires; fabric still learns nothing of creel."
  - id: F10
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md:406
    summary: "The shim is lym code that runs git raw with the repository's config and runs the repository's hooks. PATTERN-gitrepo-client-boundary requires gitexec or gitrepo, lym's hooks only and no repo programs, and the task declares no change to it."
    fix: "Add to `## PATTERN changes` a `PATTERN-gitrepo-client-boundary — changes:` bullet giving the entry's new text with the exception: the tented git shim passes the agent's own git through and runs the commit hooks inside the tent. Keep it within the rule-text cap, moving detail to the background file, which the acceptance bullet on that file then covers."
prior:
  - id: F1
    status: open
  - id: F2
    status: open
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: open
  - id: F6
    status: resolved
  - id: F7
    status: resolved
---

### [BLOCKING] The gated kinds follow a tent-written HEAD, and webster-reset admits any caller

**Location:** `_lym/discussion/decision-record.md:319`

**Issue:** D10 says a `fabric-merge` run moves no ref but the own branch, by compare-and-swap,
but the code it runs whole uses porcelain that moves whatever HEAD names.
`webster-reset` states no such rule at all.

Both the code and the records admin dirs are `[read, write]` in the tent (`grants.yaml`, `git-dir`, `records-git-dir`).
A tented session can attack another task's branch this way:

- It points the code HEAD at that branch and the records HEAD at its records branch,
  which satisfies `resolvePairWarpCheckout`.
- It matches its index and worktree with `git restore --source=<branch> --staged --worktree .`,
  which passes the shim.
- It writes `state.json` and the batch report to name the fork point as batch start and report head.
- The fork point passes D10's ancestor-of-own-tip check and `PlanReset`'s ancestor-of-HEAD check.
- The host then force-pushes that branch back on origin under a lease, and resets it locally.

No admission rule limits who asks for this kind, so D10's bound "any commit of its own branch" is false twice.
The "Unverified" report-head sentence is a research question the record still hands on.

### [MEDIUM] Merge routing, `lym fabric commit` and the writer search

**Location:** `_lym/discussion/decision-record.md:283`

**Issue:** "Inside a tent each of them asks the broker" is keyed on the tent mark,
while the record's claim that a hardener's sandbox verbs still run covers only "every other" verb.
`lym fabric commit` commits the records side alone,
so the acceptance bullet requires refusing a verb that D10's own rule and the Scope leave working.
Turn 4 still lists writes outside `gitrepo` as unverified, and omits the two `git add` methods.

### [MEDIUM] The host-git policy has no `env` or `network` section

**Location:** `_lym/discussion/decision-record.md:228`

**Issue:** D7 now names the file, placeholders, approval and refusal,
but a file holding only those and grants is refused by tenter at the pinned version.
What a program run by a host git child may reach over the network is undecided.

### [BLOCKING] The confinement cannot run the gated kinds

**Location:** `_lym/discussion/decision-record.md:326`

**Issue:** The policy grants write on the worktree, its admin dir, `objects` and `stage_dir`,
and read on the rest of the common dir.
A fast-forward `merge-in`, a merge conclude and `git reset --hard` each update a ref under `refs/heads/` and its reflog,
which Landlock refuses there.
Every merge task and every report-head reset would fail.

### [BLOCKING] The daemon copies a tent-chosen file into a tent-readable directory

**Location:** `_lym/discussion/decision-record.md:211`

**Issue:** The index lives in the admin dir the tent writes, so the tent can replace it with a symlink.
The daemon is unconfined, and the record states no rule against following it.
The "private" `stage_dir` lies under `~/.local/state/lym`, which the shipped policy grants `[read]`.
The copy is refused and dropped when it does not parse, but the tent can read it before that.
This breaks D7's bound, and lets a tented session read SSH keys or token files.

### [BLOCKING] The tent can replace the host-git policy directory

**Location:** `_lym/discussion/decision-record.md:232`

**Issue:** The agent policy grants `bolt` `[read, write]`, and `_tenter-git/` gets no read-only entry and no D9 probe.
The host-git start's write grants do not cover Bolt, so tenter follows a link planted there.
D7's bound on what host git reads and writes then depends on whichever approved policy the link names.

### [BLOCKING] A brokered reset leaves the merge in progress

**Location:** `_lym/discussion/decision-record.md:208`

**Issue:** D6 lets a reset that moves no ref run during a merge,
and D7 writes only the index, the worktree and a detached HEAD.
`git reset --hard` is git's documented way to abandon a conflicted merge (git-reset(1), "Undo a merge or pull"),
and it removes MERGE_HEAD.
Here MERGE_HEAD survives with no conflicts left, `JudgeRecordedMergeGone` sees the recorded source,
and the conclude commits HEAD's tree with the parent as second parent.
Git then treats the parent's changes as merged, so no later merge brings them back.

### [BLOCKING] The MergeTree environment question is deferred to Plan

**Location:** `_lym/discussion/decision-record.md:301`

**Issue:** The rubric rejects a fact the design rests on being found out later.
`runCheckedEnv` already exists beside the runner `MergeTree` uses.

### [BLOCKING] The daemon's git breaks the fabric boundary

**Location:** `_lym/discussion/decision-record.md:202`

**Issue:** PATTERN-fabric-boundary reads "Running git on warp or weft: only `internal/fabricengine`, in-process".
D7 runs commit, reset and stage from the daemon through `gitrepo`.
The Constraints bullet addresses only the records store and creel, not the rule.

The round-2 fixer report names no change to this line.
The incremental rule would bar a new finding there, but the constraints rule wins.

### [BLOCKING] The shim breaks the git client boundary

**Location:** `_lym/discussion/decision-record.md:406`

**Issue:** D2 to D4 have `lym gitshim` run the real git for reads and pass-through writes,
and run `pre-commit`, `prepare-commit-msg` and `commit-msg` itself.
The entry's text bars both, and only its background file is to be edited.

The round-2 fixer report names no change to these decisions' shim design.
The incremental rule would bar a new finding there, but the constraints rule wins.

## Rejected

Each is below BLOCKING and new in an incremental round, so none is a finding.

- Join identity: `liveRunToJoin` matches kind and target alone (`internal/strandbroker/decidestart.go`),
  so a `merge-stage` or `--abort` issued while a `merge-in` run is live would join it and report its result.
  Worth adding the step, paths and batch to the join key while F1 is fixed.
- D4 refuses `write-tree` and `stash`, which hook managers call.
  From memory, not run here: the `pre-commit` framework calls `git write-tree`, and lint-staged `git stash create`.
  The board entry asks the shim to pass through every form such programs use.
- The plumbing commit of D7 states no refusal of an unchanged tree without allow-empty, or of an empty message,
  where `git commit` refuses both.
- D6's embedded-repository probes still disagree and record no command;
  D6 takes the worse case, so no decision rests on it.
- The `lyt` trial timing and the tenter test-data request are the parent's to settle and stand in Open risks.
  No board note titled `Decision for tent-git-writes-via-broker:` answers either.
