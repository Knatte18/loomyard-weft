---
verdict: BLOCKING
findings:
  - id: F11
    severity: BLOCKING
    class: design
    location: "_lym/discussion/decision-record.md:352"
    summary: "D10 redescribes the merge verbs as plumbing and loses fabric's rules: a clean non-fast-forward `merge-in` is never concluded, a dirty tree is admitted and `merge --abort` then discards it, and `merge --continue` after a tented `reset --hard` commits a parent merge with none of the parent's changes."
    fix: "In D10, state that each gated merge step runs the existing flows of `internal/fabriccore/mergeflow.go` (`MergeInRule`, `MergeContinueRule`, `MergeAbortRule`, `MergeStageResolvedRule`) with their refusals, that the facts read from HEAD today (`readStarts`, `readUpToDate`, `readHeads`) read the own branch by name, and that only the action runners that follow HEAD (`runMergeStart`, `runMergeConclude`, `runMergeReset`) get plumbing-and-confined forms. State the results: a clean non-fast-forward `merge-in` commits in the same run; `merge-in` refuses a tracked-dirty tree, an in-progress merge and foreign merge state; `merge-stage` refuses a path not listed as conflicted; `merge --continue` refuses when the admin dir no longer holds the recorded MERGE_HEAD, while the second parent still comes from the checked record. New rules live in `fabriccore` with tier-0 rows. In the tented merge criterion add: a clean non-fast-forward `merge-in` lands a two-parent commit, and after a tented `reset --hard` during a conflicted merge a tented `merge --continue` makes no commit."
  - id: F12
    severity: BLOCKING
    class: design
    location: "_lym/discussion/decision-record.md:375"
    summary: "A tented `webster-reset` makes the host force-push to origin, against PATTERN-tent-exits (no GitHub write from a tent) with no declared change, and D10 does not keep the refusal when origin holds commits this checkout lacks."
    fix: "Either add a `PATTERN-tent-exits — changes:` bullet to `## PATTERN changes`, within the rule-text cap, that names the one exception (the host's leased `webster-reset` push of the caller's own branch), with a `Review:` criterion for the GitHub writes section of `pattern/PATTERN-tent-exits.md`; or have a tented `webster-reset` refuse, naming the host shell, whenever origin's branch would have to move. If the push stays, state in D10 that the run refuses when origin's branch holds commits the own branch's tip lacks, judged against the own branch read by name, and leases on the origin tip it read. `Fabric.RemoteOnlyCommits` reads the branch and tip from HEAD (`internal/fabricengine/remoteonly.go:24-31`), so it cannot serve as is. Add that refusal to the tented webster-reset criterion."
  - id: F13
    severity: BLOCKING
    class: design
    location: "_lym/discussion/decision-record.md:248"
    summary: "The host-git policy writes files the agent policy protects: it has no `read_only` pins on `commondir`, `config.worktree` or the worktree's `.git`, and in the prime its `git_dir` grant is the whole common dir, so a swapped symlink or a filter can redirect later unconfined git."
    fix: "In D7, give `hostgitpolicy/grants.yaml` `read_only` entries for `${git_dir}/commondir` (`missing: skip`), `${worktree}/.git` (`type: file`) and `${git_dir}/config.worktree` (`missing: forbid`), and state in the bound that on a host without the `namespaces` layer nothing is mounted and these stay writable. In D6, refuse every brokered operation in the prime, stages and ref-less resets included, since `git_dir` there is the common dir. In D8, state how the agent policy's `git-dir` grant behaves for a prime session, where it covers `refs` and `logs` (unverified: whether a tented prime start passes today, since `git-commondir` is `missing: refuse` and a prime's git dir holds no `commondir`). Add a criterion: a child under the host-git policy cannot write the admin dir's `commondir`."
  - id: F14
    severity: BLOCKING
    class: design
    location: "_lym/discussion/decision-record.md:243"
    summary: "The unconfined `update-ref` run in the worktree also appends to the HEAD reflog in the tent-writable admin dir, and git follows a symlink there, so D7's no-follow rule cannot hold: a tented session can have the host append to any operator file, the code store's `config` or `packed-refs` included."
    fix: "In D7, state that every unconfined ref update, the gated kinds' included, runs with the common dir as git dir (`--git-dir=<common dir>`), so HEAD is the main worktree's and git writes no reflog in the caller's admin dir, and that the detached-HEAD write of D6 is a host file write under the no-follow rule, never a git ref update. Add a host-execution row: with the admin dir's `logs/HEAD` replaced by a symlink to a marker file, a brokered commit lands and the marker is unchanged. Unverified here: the symlink behaviour is read from git's files ref backend, not run; the row pins it."
  - id: F15
    severity: BLOCKING
    class: consistency
    location: "_lym/discussion/decision-record.md:225"
    summary: "D7 puts the host-private directory beside lym's per-user state directory and makes per-stage scratch directories there, while PATTERN-lym-files requires state a confined session must not reach to lie under that directory and temp directories under `lymtemp`; no change is declared."
    fix: "Name `lym-host` under lym's per-user state directory in `internal/lymdirs`. The tent's read grant there then exposes only a copy of the index the session already writes, since D7 opens `index` without following a symlink and takes a regular file only. Add a `PATTERN-lym-files — changes:` bullet for the per-stage scratch directory outside `lymtemp`, whose run dirs lie under the tent-writable `lym_temp` grant, with its `Review:` criterion for the background file. Update D7's two sentences on the directory's place and the matching auto-mode assumption."
prior:
  - id: F1
    status: resolved
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
---

# Discussion review, round 4

The findings of round 3 are resolved in the text.
The new findings sit on the D7 and D10 text that answered them.
No experiment was run, since this review writes only this file; claims about git and tenter rest on code and docs read.

### [BLOCKING] The gated merge verbs drop fabric's rules

**Location:** `_lym/discussion/decision-record.md:352-365`
**Issue:** Three behaviours change against `internal/fabriccore/mergeflow.go`.

- D10 sends every non-fast-forward `merge-in` to "writes `MERGE_HEAD` ... and no ref moves".
  Today a clean staged merge concludes in the same run (`mergeFlow`, `awaitsConclude`).
  A merge task's body tells the writer to run `merge --continue` only on a conflict (`internal/beamcli/mergeparent.go`).
- D10 refuses only an overwrite of an uncommitted change, where `mergeRefusal` refuses any tracked dirt.
  `resetMergeSides` (`internal/fabricengine/destroy.go`) relies on that refusal when an abort resets hard,
  so D10's abort discards work that predates the merge.
  The in-progress, foreign-state and not-conflicted-path refusals are unstated too.
- D6 admits `reset --hard` during a conflicted merge, and D7 removes `MERGE_HEAD`.
  D10's `merge --continue` then writes the own tip's tree with `warp_source` as second parent.
  Fabric refuses this today through `JudgeRecordedMergeGone`.
  The criterion that says it "makes no commit" sits in the D6/D7 test, not the tented path.

The record also never places these verbs' rules in `fabriccore`, as `PATTERN-fabric-core` asks.

### [BLOCKING] `webster-reset` pushes to origin on a tent's request

**Location:** `_lym/discussion/decision-record.md:375-386`
**Issue:** `PATTERN-tent-exits` says "Writing to GitHub from a tent: none", and that the verbs that would push refuse inside a tent.
D10 has a tented verb cause a host push that rewinds origin's branch, to a target read from tent-written files.
`## PATTERN changes` declares no change, and the Constraints bullet on the entry speaks of D4's `push` alone.
Today's reset also refuses when origin holds commits HEAD lacks (`moveRemoteTaskBranch`).
D10 names a leased push only, and a lease on a freshly read tip does not protect another machine's commits.

### [BLOCKING] The host-git policy can write what the tent may not

**Location:** `_lym/discussion/decision-record.md:246-253, 274-280`
**Issue:** The agent policy pins `${git_dir}/commondir` and `${worktree}/.git` read-only and forbids `config.worktree`.
The host-git policy grants write on the admin dir and the worktree root with no `read_only` section.
D7's bound admits a directory swapped for a symlink during checkout, with writes "inside the worktree and its admin dir".
A tracked file `d/commondir` checked out through `d` swapped to the admin dir replaces `commondir` with chosen content.
Later unconfined lym git then reads a common dir the session chose, whose config can name programs gitexec does not override.
In the prime, `git_dir` is the common dir itself, so "it grants no write on the code store's `refs` or `logs`" is false,
and D6 admits stages and ref-less resets there.

### [BLOCKING] Ref updates follow a symlink the tent plants

**Location:** `_lym/discussion/decision-record.md:227-230, 242-243`
**Issue:** `update-ref` on the branch HEAD names also logs to that worktree's `logs/HEAD`, which lies in the admin dir.
The tent writes that directory, and git opens a reflog for appending without refusing a symlink.
D7's rule covers files the host opens itself, not the ones git opens in an unconfined child.
An appended line in `packed-refs` or `config` of the code store breaks git for every worktree,
which is the harm the task exists to prevent.
Other unconfined git of lym's in a tented worktree shares the exposure today; the broker makes it callable on demand.

### [BLOCKING] The host-private directory departs from `PATTERN-lym-files`

**Location:** `_lym/discussion/decision-record.md:225-226`
**Issue:** The entry places "worktree state a confined session must not reach under the user state dir" and temp via `lymtemp`.
D7 places `lym-host` beside the state directory and makes a directory per stage in it.
Round 3's F5 fix asked for a place outside that tree; the listed constraint wins over it.
The reason for that fix, a copy the tent could read, is met by the no-follow open D7 now states.

## Rejected

Settled as no defect:

- Focus 2: ref and reflog updates run outside the confinement, so the host-git policy need not permit them.
- Focus 7: the `env` and `network` sections are stated, and the bound names the network a run program gets.
- Focus 10: `runCheckedEnv` carries both variables, and the in-tent `MergeTree` criterion pins git's behaviour.
- Unconfined host reads in `webster-reset` (`git diff HEAD` in `PlanReset`) running a nested filter:
  lym's git sets `diff.ignoreSubmodules=all` (`internal/gitexec/doc.go`), so porcelain reads stay out of gitlinks.

Seen, and not raised because an incremental round takes new findings at BLOCKING only:

- D10 admits the Master by the exact role `webster`, while reed numbers a held role `webster-2` (`agentname.NumberRole`);
  `agentname.MatchesRole` is the existing test for a Master.
- `merge-in`'s source comes from the task's origin record in the records worktree, which the tent writes,
  so "takes no branch from the caller" bounds less than it reads.
- D7 moves the ref before a `--mixed` or `--hard` reset takes `index.lock`, unlike its own stage and `merge-in`.
- D4 runs hooks in the tent; a hook environment that puts git's exec path first on PATH would bypass the shim.
- The open risk on a tenter test data copy of the host-git policy is left unresearched.
