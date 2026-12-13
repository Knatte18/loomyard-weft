# Support log — tent-git-writes-via-broker

## Interview

### Turn 1 — exploration (autonomous, no advisors)

The session ran autonomously; every pick below is an auto-pick in the question ledger.
The board holds no `Decision for tent-git-writes-via-broker:` note.
Related entries read: the project `closed-area`, the notes `git-under-tent-f-followup-1aebb4`, `autorun-files-read-only-policy` and `area-trial-lyt`; `lym loom peers` shows no peer touching the broker, the shim or the policy.

Facts found:

- The shipped policy grants `[read, write]` on the code store's `objects`, `refs` and `logs`, on the worktree's admin dir and on Bolt's common dir's three; the common dirs' roots are `[read]`.
- The policy must match tenter's lym-agent test data at the pinned tenter version, so a grant change needs tenter's repository first (as the autorun note found).
- `gitexec` spawns `git` from PATH with no pinned path, so a shim on PATH would catch lym's own in-tent git unless it resolves around it.
- The strand broker's requests are a closed set placed by credentials and identity record; its pattern bars caller text, which a commit message is.
- Agents commit their own code by stencil instruction ("commit with normal git"); lym commits records and has no verb that commits code for an agent.
- In-tent lym verbs that write the code store: only `lym fabric` write verbs; gate, card verify, farm, loom decision, board and creel write none; the review tree snapshot and format step run in host-run drivers; batten's arm refuses in a tent.
  Superseded by Turn 4's round-2 search, which found webster and beam verbs too.
- Recent transcripts (3000 of the last 14 days' loomyard transcripts, about 24k git calls): reads dominate (log 6405, diff 4442, status 2915, show 1845); writes are `commit` 2859 (about 2300 `-m`, 227 `-F`, 165 `-am`, 42 `--allow-empty`), `add` 2454 (about 2150 paths, 278 `-A`, 9 `-u`), `fetch` 123 (mostly `-C` into other repositories), `checkout` 58 (about 70 `--detach <sha>` across forms), `rm` 41, `reset` 13, `mv` 12, `stash` 10, `merge` 3; no rebase, cherry-pick, revert, update-ref or full-path git.
- tenter's `read_only` mounts can narrow a write grant but need the namespaces layer; dropping the grant does it with Landlock alone.

### Turn 4 — facts read for the round-1 fixes

- In-tent code-store writers, the search behind D10 (round 2): every exported method of `internal/gitrepo` that writes a common dir's objects, refs or logs, read to confirm the write,
  with each caller under `internal/` and `cmd/` traced up to the cobra verbs that reach it, and each verb checked against the stencils, `contracts/orchrole/orch-role.md`, `internal/fabriccli/roleguard.go` and every `tenting.Inside()` and `NoBrokerRequest` site.
  - Entry points: objects (`WriteBlob`, `WriteFileBlob`, `WriteTree`, `WriteRootCommitAs`, `WriteIndexTree`, `MergeTree`, `WriteCommitTree`, `WriteCommitTreeAs`, `TakePack`);
    commits (`StageAndCommit`, `CommitEmpty`, `CommitPathAllowEmpty`, `CommitPaths`, `StageAllAndCommit`); merges, stages, resets and cherry-picks (`MergeStart*`, `MergeConclude`, `StageResolved`, `StageTrackedChanges`, `MergeFFOnly`, `ResetHard`, `ResetKeep`, `CherryPick`, `CherryPickAbort`);
    refs (`CreateTag`, `CreateAnnotatedTag`, `CreateBranchAt`, `CreateTrackingBranch`, `SwitchToNewBranch`, `AddWorktree`, `RepairWorktree`); remote traffic (`Fetch`, `Pull`, `FetchWithArgs`, `FetchUnderHeldRemoteRefs`, the push family, `DropRemoteTracking`, `DeleteRemoteTrackingRef`, `DeleteRemoteTagsLeased`);
    history rewrites (`ImportChain`, `ExpireUnreachableReflog`).
  - In-tent flows that write the code store and do not refuse there today:
    the merge-task writer's `lym fabric merge-in`, `merge-stage`, `merge --continue` and `merge --abort`;
    Master's `lym webster reset --to report-head`, reaching `ResetPairCode`; Master's `record-batch`, `recover-batch`, `recheck` and `accept-audit`, reaching `MergeTree` through `internal/websterengine/gitwrap.go:202`;
    a darn writer's bench-pair `lym fabric add`, `remove` and detached `push`; a hardener's verbs, which act on sandbox hubs;
    the orch's `lym fabric add` (`AddWorktree`, branch creation), which the role guard passes for the orch, since an orch session is started tented (`internal/orchcli/start.go`, `internal/shuttleengine/tenter.go`);
    the orch's `lym beam ready`, whose parent-merged judgment fetches in `ReadParentTips` (`internal/fabricengine/parenttips.go`) before its tent checks in `internal/beamcli/land.go`;
    and the orch's `lym beam merge-parent`, through the same fetch and `MergeTree` in `ParentConflicts`.
  - Writers already refusing in a tent or running on the host: loom step, run, start and resume, batten cancel, pair teardown, the detached pusher, `lym beam pr`, `lym beam start` and `stop --all`.
    The board, config, drift, selfreport, loom and webster records commits write the records store, and farm serve writes a temporary repository.
  - Unverified: whether orch-run fabric verbs other than `add` are used; whether `lym beam create`, `batten run`, `adopt` or `board merge` start a detached process inside the orch's tent that adds a pair;
    and whether loom verbs other than step, run, start and resume run driver rows in-process.
  - `lym fabric commit` writes the records side alone: it commits `fabriclayout.ScopedPathspec` over the routing names (`internal/fabriccli/weft_verbs.go`), so it is no code-store writer (round 3).
  - git spawned through `gitexec` outside `gitrepo` (round 3): `internal/fabricengine/destroy.go` and `housekeeping.go` write the code store's refs and worktrees that way,
    with `update-ref`, `branch -D`, `worktree remove`, `worktree prune`, `checkout` and `switch`.
    They are reached from the `lym fabric` verbs and `lym webster reset` (`ResetPairCode`), which D10 decides, from the pair teardown runner, which refuses in a tent,
    and from the prime's dobby (`internal/beamcli/dobbyprime.go`), whose `ExpireOriginArchiveTags` expires the records store's archive tags.
- No `LYM_*` variable hands a session its code store: `internal/agentname` reads `LYM_BIN`, `LYM_PARENT` and `LYM_STRAND_NAME` only.
- The identity record, `reedengine.StrandIdentity`, holds the worktree anchor and no branch; the broker's worktree facts, `strandbroker.Worktree`, hold the slug, empty in the prime.
  `fabricengine.Topology.PairTaskBranch` reads the task worktree's branch first, which is its HEAD.
- The background pusher's push holds the code store's remote-refs lock while it writes remote-tracking refs (`internal/fabricengine/doc.go`, `internal/gitrepo/doc.go`); its own pusher lock spans its whole push loop.
- creel's client answers an exchange that timed out after it was written by naming `lym shuttle join <id>` (`internal/creelengine/brokercall.go`).
- The hub runs untented: `_bolt/_lym/config` holds no `shuttle.tenting` key.

### Turn 2 — design picks

Each question with its recommendation and the alternatives weighed; all auto-picked as recommended.

1. Request shape: typed operations (recommended) versus forwarding git's argv to the host. Typed keeps the host from reading agent-named files (`commit -F ~/.ssh/...`) and running option-borne programs.
2. Which subcommands forward: `add`, `commit`, `reset` (recommended), the forms that need the common dir; `rm`, `mv`, `checkout --detach` and `restore` write only the worktree's own admin dir and pass through.
3. Stash: refuse (recommended) versus broker; `refs/stash` is shared by every worktree.
4. Fetch and pull: refuse (recommended); lym's pusher and fabric keep origin current, and the 118 fetches seen target other repositories.
5. Reset bound: target must contain the floor (recommended) versus ancestors only, which would block redoing a reset.
6. Shim for code runs: none (recommended); tests make many git calls in their own repositories.
7. Shim location: a state dir with a new read-and-exec grant (recommended) versus the session's TMPDIR, which needs no grant but which the session can empty.
8. Execution: synchronous in creel's daemon (recommended) versus a detached host runner and join.
9. Old approved policies: refuse the start (recommended) versus a warning; tenting runs only on the trial hub.
10. Records store: a follow-up note (recommended) versus closing it here, which would route lym's own board and records verbs.

### Turn 3 — lens review

All six forks returned a report; none returned nothing.
Duplicates merged across lenses are listed once, with every lens that raised them.

- interactions, walkthrough, bound-breaker — BLOCKING: HEAD in the writable admin dir can be flipped between the check and the host's porcelain commit or reset, moving another branch. Fixed: D6 reads the own branch from lym's records, D7 commits with an explicit parent and moves the named ref by compare-and-swap, never following HEAD; new host-execution criterion.
- bound-breaker — BLOCKING: the host's `git add` runs a filter an embedded repository's config names, and the freeze is no guard under the shipped policy, which has no `git_check`. Fixed: D6 refuses a stage reaching an embedded repository or gitlink; D7 drops the freeze claim and says why.
- existing-paths — BLOCKING: `lym claude run` and `login` sessions get the dropped grants but no shim and no identity record. Fixed: named out of scope with the loss stated as D6's bound and in Scope; plan note names `internal/claudecli/machine.go`.
- interactions, existing-paths, walkthrough, bound-breaker — MEDIUM: one per-user shim script repointed by every hub's start and written non-atomically. Fixed: D1 keys the directory by lym binary path and writes by rename; bound for a removed binary.
- bound-breaker — MEDIUM: a reset to another task's tip passes "contains the floor". Fixed: D6 also requires the target be an ancestor of the tip or in the branch's reflog.
- board-scope — MEDIUM: brokered commits skip the repository's commit hooks the entry expects to work. Fixed: D4 runs `pre-commit` and `commit-msg` inside the tent before forwarding; non-gating hooks stated as a bound.
- board-scope — LOW: D4 narrows the entry's forwarded list. Fixed: D4's rationale states why `branch`, `tag` and `update-ref` are refused.
- board-scope — LOW (decision): D9's refusal against the `lyt` trial and a joint tenter request with the autorun note. Fixed: added to Open risks for the parent.
- interactions, walkthrough — LOW: HEAD and floor rules over-refuse stages and path-form resets. Fixed: D6 scopes them to commits and ref-moving resets.
- interactions — LOW: `-C` into another checkout of the store gets a misleading message. Fixed: D4 names it.
- interactions — LOW: the floor is forgeable until D8 lands. Fixed: D6's bound ties the two to land together.
- interactions — LOW: D2's criterion held by the wrong test. Fixed: names a `gitexec` test of the shared resolver.
- interactions — LOW: no floor defined. Fixed: D6 refuses a reset with no floor.
- existing-paths — LOW: D2's claim too broad. Fixed: D2 names gitexec's separate spawns and the raw read spawns that pass through.
- walkthrough — LOW: `git commit <pathspec>` unstated. Fixed: refused in D4 with the add-then-commit way forward.
- walkthrough — LOW: a timeout after accept hides a landed commit. Fixed: D5's failure message names checking `git log` and `git status`.
- walkthrough, bound-breaker — LOW: "no extra process" inexact. Fixed: D3 says no extra git process.
- bound-breaker — LOW: aliases and unknown global options misread. Fixed: D3 expands aliases; unknown options fall to D4's bound.
- bound-breaker — LOW: common-dir string compare misses symlinked paths. Fixed: D3 compares resolved real paths.
- leanness — LOW: D4's pointer to the support log. Fixed: the transcript facts inlined.
- leanness — LOW: Constraints restating D1 and D7. Fixed: the cli-cobra, lym-files and engine-parity bullets cut; the gitrepo bullet keeps only `add -f`.
- leanness — LOW: D10's checked-verb list. Fixed: compressed to one clause.
- leanness — LOW: D5's rationale argues a rejected alternative. Fixed: clause cut.
- leanness — LOW: Auto-mode bullets repeat decisions. Rejected: each bullet is one short line naming the assumption and its decision, which the section exists to list.
- leanness — LOW: the shell-guard plan note repeats D4. Fixed: folded into D4's bound, note cut.
- leanness — LOW: figure measured on `lyt`, which the run cannot reach. Fixed: measured in a tented task worktree of the run's own hub.

## Rejected alternatives

- Forwarding git's argv to the host: the host would read any file a `-F`, `--template` or pathspec names and honour option-borne programs; the broker's pattern bars a command line.
- A reference-transaction hook enforcing ref rules on argv-forwarded git: it guards refs but not the host-side file reads, and it would run for every lym git call.
- Keeping `objects` writable and dropping only `refs` and `logs`: the entry's fault includes deleting the object store.
- A `read_only` mount on the code store's three directories: needs the namespaces layer, while dropping the grant needs Landlock alone.
- The shim in the session's TMPDIR: no grant change, but the session can delete or replace it, and the grant change is needed anyway.
- An `argv[0]` dispatch of the lym binary linked as `git`: it bypasses the one cobra root.
- Brokering `stash`: shared `refs/stash` lets one session pop or drop another's entry.
- Brokering `fetch`: no run needs it in the code store, and it adds a host network call on agent request.
- The shim for gate tiers: per-call cost on tests' own repositories with nothing gained.
- One shim script per user holding the last starter's lym: hubs on one machine run different builds, so each start would repoint the others' sessions.
- Host porcelain `git commit` and `git reset` following HEAD: the tent can rewrite HEAD between the check and the run.
- Relying on tenter's freeze for host-side filters: the shipped policy has no `git_check`, so no freeze runs.
- Giving `lym claude run` sessions a broker placement: they have no pane identity record, and a new placement path for operator sessions is a design of its own.
- Skipping repository commit hooks for brokered commits: silently drops a hub's commit checks.
- Closing the records store here: in-tent lym writes it daily, so it needs its own routing design.

## Review rounds

### Round 1

Seventeen findings, all fixed; none disputed or deferred.

- F1, F2: D10 routes the merge-task steps and Master's report-head reset to the host as the gated kinds `fabric-merge` and `webster-reset`, and records the search behind it (Turn 4).
- F3, F7: D4 states the hooks' environment and message file, runs `prepare-commit-msg`, and lets a hook's `git add` into the caller's own admin dir and index through.
- F4, F10: D7 stages against a private index copy checked for gitlinks before and after the add, and runs worktree-touching host git under a tenter confinement.
- F5: the stage request drops its directory; the shim rewrites pathspecs relative to the worktree root.
- F6: `commit -a` is a brokered stage, then the hooks, then the commit; the commit operation drops its all switch.
- F8: D7 re-reads the floor under the remote-refs lock before the swap.
- F9: D2's resolver skips every entry under the shim root.
- F11: the figure is measured without a tent for the pass-through and in the tier-2 harness for the commit.
- F12: D3 names `LYM_CODE_STORE`; D6 reads the own branch from the slug and the pair branch names, and refuses ref writes in the prime.
- F13, F14: a reset that moves no ref is defined; the path form of `reset` passes through.
- F15, F16, F17: the global location options are refused, the alias read counted, the reflog trusted only for host-marked entries, a differing script rewritten, and the timeout message chosen per verb.

### Round 2

Seven findings, all fixed; none disputed or deferred.

- F1: D10 admits `fabric-merge` only from a merge task's writer, checks abort's and conclude's commits from the tent-writable merge record against host-read facts, and states `webster-reset`'s target as tent-written with an ancestor-or-reflog check and its bound.
- F2: the search behind D10 starts from `gitrepo`'s write entry points (Turn 4). D10 decides each flow it found, keys the `lym fabric` refusal on the code store, and has `webster-reset` ask the broker before the state lease.
- F3: D6 states both probes' results per stage form, the host-execution criterion pins them, and D7's bound names the confinement's write on objects for any program a host git child runs.
- F4: D7 takes the push round lock and the remote-refs lock, and checks the target against origin's tip as well as the tracking ref.
- F5: D7 names the host-git policy, its placeholders, approval and the broker's refusal while unapproved, and stages in a private directory.
- F6: D3 names `LYM_WORKTREE`; D4 roots a hook's `add` there.
- F7: D7 states the reset steps per mode; D6 writes a detached HEAD and refuses a no-ref reset that git would turn into a move of another branch.

### Round 3

- F1, F4: both gated kinds act on the own branch read from the slug, through `fabricengine` verbs that move refs and make commits by plumbing outside the host-git confinement and write the index and worktree under it;
  `webster-reset` admits only the worktree's Master strand, and its report-head question is answered by `PlanReset`'s ancestor-of-HEAD check.
- F2: the merge verbs reach the broker only in the code store; `lym fabric commit` dropped as a code-store writer (Turn 4); the shed driver's repair verbs named in D10's bound.
- F3, F5, F6: the host-git policy states its `env` and `network` sections; the stage's index copy sits in a host-private directory and the unconfined host follows no symlink the tent can plant; the policy's config directory moves out of Bolt into lym's per-user state directory, and D9 probes it.
- F7: a brokered `--mixed` or `--hard` reset removes the merge state, and `--soft` refuses during a merge.
- F8: D10 answers the `MergeTree` environment question from `runCheckedEnv`.
- F9, F10: the host operations live in `fabricengine`; `PATTERN-gitrepo-client-boundary` gains the shim's exception.

### Round 4

- F11: each `fabric-merge` step runs fabric's existing merge flow with its refusals; only the runners that follow HEAD get plumbing-and-confined forms.
- F12: the host's `webster-reset` push stays, refuses when origin holds commits the own branch lacks, and `PATTERN-tent-exits` declares it as the one GitHub write a tent can cause.
- F13: the host-git policy pins `commondir`, `config.worktree` and the worktree's `.git`; the broker refuses every operation in the prime; D8 and D9 state the prime's `git-dir` grant.
- F14: unconfined ref updates run with the common dir as git dir, so no reflog is written in the tent-writable admin dir.
- F15: `lym-host` moves under lym's per-user state directory; `PATTERN-lym-files` declares its per-stage directories as an exception to `lymtemp`.

## Question ledger

- Q1 request shape — auto-pick: typed operations. Resolved.
- Q2 forwarded subcommands — auto-pick: `add`, `commit`, `reset`. Resolved.
- Q3 stash — auto-pick: refuse in the code store. Resolved.
- Q4 fetch and pull — auto-pick: refuse in the code store. Resolved.
- Q5 reset bound — auto-pick: target contains the floor. Resolved.
- Q6 shim for code runs — auto-pick: none. Resolved.
- Q7 shim location — auto-pick: state dir with a read-and-exec grant. Resolved.
- Q8 execution — auto-pick: synchronous in the daemon. Resolved.
- Q9 old approved policies — auto-pick: refuse the start. Resolved.
- Q10 records store — auto-pick: follow-up note in `closed-area`. Resolved.
- Q11 tenter test data change — open, for the parent: the grant change needs tenter's repository at a pinnable version (Open risks).
- Q12 commit hooks — auto-pick after the lens review: the shim runs `pre-commit` and `commit-msg` inside the tent. Resolved.
- Q13 `lym claude run` sessions — auto-pick after the lens review: out of scope, the loss stated. Resolved.
- Q14 landing timing against the `lyt` trial — open, for the parent (Open risks).
- Q15 tented merge tasks and Master's report-head reset — auto-pick in round 1: new gated kinds run on the host. Resolved.
- Q16 the prime's own branch — auto-pick in round 1: no record exists, so the prime refuses brokered ref writes. Resolved.
- Q17 symlink swaps during host git — auto-pick in round 1: a tenter confinement on the host's worktree-touching git. Resolved.
- Q18 a tented orch's `lym fabric add` and a darn writer's bench pairs — auto-pick in round 2: refuse, naming the host shell, versus a new gated kind. Resolved; the `lyt` trial's need is in Open risks.
- Q19 in-tent `MergeTree` — auto-pick in round 2: a private object directory with the code store as an alternate, versus routing the judgment to the host. Resolved.
- Q20 the host-git policy — auto-pick in round 2: one policy for every operation, versus one per operation with a read-only objects grant for resets. Resolved.
- Q21 where the gated kinds' ref moves run — auto-pick in round 3: by plumbing outside the confinement, which confines only index and worktree writes, versus a second policy granting `refs` and `logs`, under which a filter could move any ref. Resolved.
