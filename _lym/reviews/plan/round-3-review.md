---
verdict: BLOCKING
prior:
  - id: F18
    status: resolved
  - id: F19
    status: open
  - id: F20
    status: resolved
  - id: F21
    status: resolved
  - id: F22
    status: resolved
  - id: F23
    status: resolved
findings:
  - id: F24
    carries: F19
    severity: BLOCKING
    class: scope
    location: _lym/plan/12-webster-reset-host-run.md:160
    summary: "The added decision 'Host git writes no reflog and follows no planted link' is in no card. No card passes core.logAllRefUpdates=false, card 7 (lines 161 and 200) still writes and tests a reflog entry, and card 12 (lines 160-161) still accepts reflog appends through a planted link."
    fix: "(1) Card 2: add a gitexec process switch (for example StopReflogs) under which confinedArgs puts -c core.logAllRefUpdates=false on every later git, wrapped ones included; card 13: lym loom broker-run sets it before both host kinds, so the code store, worktree and records git all carry it. (2) The flag alone does not keep the decision: git-config(1) says that with it off a reflog is still appended to when its file exists. So before each host ref update or commit, lstat every reflog it would append to, its directories included, and refuse a link through a fabriccore rule (card 6): in the code store logs/refs/heads/<own>, logs/refs/remotes/origin/<own> and every log under logs/refs/remotes the host fetch can move; in the records side logs/HEAD of the records admin dir, the records branch's log and its tracking log. (3) Card 7: drop the line 161 sentence that the entry lands in the common dir's logs, and replace the line 200 assertion on the lym host run mark with rows: a symlinked branch reflog refuses with its target unchanged, and a branch with no reflog gets none. (4) Card 12: rewrite the line 160-161 bound to match. Two choices for what remains (the gap between lstat and git's append while the tent runs, and git's and the push's own lock, exclude and bookkeeping files): the parent records each as a bound in D7, as the added entry requires, or host git is confined there too, which is a new design."
  - id: F25
    severity: BLOCKING
    class: design
    location: _lym/plan/12-webster-reset-host-run.md:178
    summary: "The reset's leased push deadlocks on its own locks. Card 7's ResetMoving holds the push round and remote-refs locks and then calls UpdateRemoteBranchLeased, which takes both again, blocking, on new file descriptors, so card 12's rows that move origin's branch never return."
    fix: "Card 3: add a gitrepo method for a leased push by a holder of both locks, for example UpdateRemoteBranchLeasedUnderHeldLocks: one git push with --force-with-lease outside pushInRound, then the tracking ref written through moveTrackingRef without HoldRemoteRefs. It calls a runner, so pin it in cmd/lym/gitrepoboundary_test.go. Card 7: pushOwnBranchLeased calls it instead of UpdateRemoteBranchLeased, the new call token joins destructiveGuardBannedTokens in cmd/lym/destructiveguard_test.go (the existing token does not match the new name), and TestHostGit gains a ResetMoving row with Push set against an origin. The added Create and Uses targets pass validate-plan --overlay."
  - id: F26
    severity: BLOCKING
    class: design
    location: _lym/plan/08-fabricengine-host-merge-steps.md:117
    summary: "The host fetch, moved onto the common-dir handle, cannot run: FetchWithArgs takes the remote-refs lock through CommonDir(), which reads dotgit.Read(path) and fails on a path that is itself a git dir. Card 8 logs the failure and goes on, so a host merge-in silently merges stale tracking refs; card 7's try-locks fail the same way."
    fix: "Card 3: state that NewAtGitDir presets the handle's geometry (GitDir and CommonDir both gitDir, through geometryOnce) so no dotgit.Read runs, and have TestOwnBranchPlumbing assert on a NewAtGitDir handle that CommonDir answers gitDir, a fetch from a local origin moves the tracking ref, and TryHoldRemoteRefs takes the lock. Card 8: add a row that HostMergeIn merges a parent commit only origin holds."
  - id: F27
    severity: BLOCKING
    class: scope
    location: _lym/plan/12-webster-reset-host-run.md:131
    summary: "Card 12 keeps the origin fetch in the task worktree. It is an unconfined ref update with the caller's tent-writable admin dir as git dir, while D7 requires every unconfined ref update to run with --git-dir=<common dir>."
    fix: "In card 12, run the whole origin read of HostResetOwnBranch (ls-remote, fetch with --no-write-fetch-head, rev-list) on the HostGit common-dir handle: move the body of RemoteOnlyCommitsOf into an unexported function that takes the repo and the directory, RemoteOnlyCommitsOf delegating with f.code. HostResetOwnBranch's signature takes no HostGit although it calls ResetMoving, so give it the one ResetForTent opened, as a *HostGit parameter. This needs F26's fix for the handle to fetch. Keep the FETCH_HEAD row."
  - id: F28
    severity: BLOCKING
    class: design
    location: _lym/plan/08-fabricengine-host-merge-steps.md:131
    summary: "Card 8 decides new merge rules inside fabricengine: which of four sources supplies the conclude message, and (line 125) whether runMergeStart fast-forwards or merges. D10 and PATTERN-fabric-core put such rules in fabriccore with tier0 rows."
    fix: "Card 6: add Create targets plan:internal/fabriccore#HostMergeMessage (func HostMergeMessage(told, recorded, prepared, parent, own string) string) and plan:internal/fabriccore#HostMergeFastForwards (func HostMergeFastForwards(sourceDescendsFromTip bool) bool), with rows in TestHostRunRules. Card 8: list both under Uses and state that runMergeStart and runMergeConclude only read the facts and act on the answers. The added targets pass validate-plan --overlay."
  - id: F29
    severity: BLOCKING
    class: consistency
    location: _lym/plan/07-fabricengine-host-git-verbs.md:204
    summary: "TestHostGit, a fabricengine test, is given a subtest that pins internal/lock's no-follow acquire. PATTERN-fabric-core puts a test of another module's behaviour in that module's package."
    fix: "In card 7, remove the lock.AcquireWriteLockNoFollow subtest from TestHostGit and add it as a subtest of TestTryAcquireWriteLock in internal/lock, listing internal/lock_test#TestTryAcquireWriteLock under Edit (passes validate-plan --overlay). That the moved assertion still fails once the code it covers is broken is unverified, since the code does not exist yet."
---

### [BLOCKING] Host git still writes reflogs, against the added decision

**Location:** `_lym/plan/12-webster-reset-host-run.md:160`, `_lym/plan/07-fabricengine-host-git-verbs.md:161` and `:200`
**Issue:** The decision record now requires every host git run for a tented session to write no reflog, and to refuse a linked git file or name the remaining write as a bound in D7.
A search of the cards finds no `logAllRefUpdates`.
The installed `man git-config` (git 2.53.0) says of this key that updates are appended to the log file "but only when the file exists",
so a fix that only adds the flag still follows a reflog the tent replaced with a link.
D7's older sentence, that each ref move writes a reflog entry with the broker's mark, is overridden by the later entry.

### [BLOCKING] The leased push waits for locks its own caller holds

**Location:** `_lym/plan/12-webster-reset-host-run.md:178`, fix site `_lym/plan/07-fabricengine-host-git-verbs.md` (`ResetMoving`)
**Issue:** `UpdateRemoteBranchLeased` (`internal/gitrepo/push.go`) calls `pushInRound`, and `pushManyInRound` (`internal/gitrepo/pushround.go`) calls the blocking `lock.AcquireWriteLock` on the push round lock.
`recordLandedPush` then takes the remote-refs lock, whose holder doc in `internal/gitrepo/remoterefslock.go` says the lock is not reentrant and a holder runs no push.
`lock` uses `flock` on a fresh descriptor per acquire, so the second acquire in one process blocks forever.

### [BLOCKING] The common-dir handle has no common dir

**Location:** `_lym/plan/08-fabricengine-host-merge-steps.md:117`, fix site card 3
**Issue:** `Repo.CommonDir` (`internal/gitrepo/gitrepo.go`) answers from `dotgit.Read(r.path)`, and `dotgit.Read` stats `<path>/.git`.
The code store's common dir holds no `.git` entry, and card 3 gives `NewAtGitDir` only `--git-dir` and a working directory, as `NewBare` has.
`FetchWithArgs`, `HoldRemoteRefs`, the try-locks and the push round all start from `CommonDir`.
This came in with the F18 fix, which moved the fetch onto that handle.

### [BLOCKING] The reset's fetch updates refs from the task worktree

**Location:** `_lym/plan/12-webster-reset-host-run.md:131`
**Issue:** The card adds `--no-write-fetch-head`, which closes the `FETCH_HEAD` write, but keeps the fetch in the task worktree.
Card 8 runs its own host fetch on the common-dir handle, as D7's rule for unconfined ref updates requires.

### [BLOCKING] Merge rules decided in the engine

**Location:** `_lym/plan/08-fabricengine-host-merge-steps.md:125` and `:131`
**Issue:** D10 says any new rule the plumbing forms need lives in `fabriccore` with tier0 rows.
Card 6 carries the refusals, but neither the fast-forward choice nor the message precedence.

### [BLOCKING] A lock test placed in fabric's engine

**Location:** `_lym/plan/07-fabricengine-host-git-verbs.md:204`
**Issue:** `PATTERN-fabric-core`, Tests: a test that pins another module's behaviour belongs to that module's package.

## Rejected

Each item below was checked and is not a finding of this round.
The first group is real, but sits on text this round's fixes did not change or is below BLOCKING, so the incremental rule bars it.
The first two items will fail the gate during implementation.

- Card 2 adds `gitexec.RunWrapped`. `TestTierPurity_UntaggedTestsSpawnNothing` fails on any exported `gitexec` `Run*` name with no row in `bannedTokens`, and no card edits `cmd/lym/tierpurity_test.go`.
- Card 3 adds methods that call `runChecked`. `cmd/lym/gitrepoboundary_test.go` pins that method set exactly (`gitrepoPinnedRunBoundMethods`), and no card edits it; its `gitexecEntryPoints` also lacks `RunWrapped`.
- Card 14 gives `internal/fabriccli` new imports of `creelcli`, `shuttleengines` and the broker. `PATTERN-fabric-boundary`'s Fabric isolation rule says a change never extends `fabriccli`'s imports of modules above fabric, beyond the seam installer's.
- Cards 13 and 14: a tented `merge --continue -m` drops the message, since `GatedArgs` carries none. A refused continue also loses the `unresolved` paths, and the tented envelope lacks `mutations`, `partial` and the merge-in warnings.
- Card 10 replaces the whole `PATTERN-strand-broker` overview line with the closed-request sentence, dropping the rest of the entry. It follows the record's declared text, so the parent would have to widen that text.
- Cards 8 and 12 against D7's no-follow rule: card 8 says every worktree read runs confined, but `gitrepo` reads such as `CurrentSHA`, `RefSHA` and `RemoteURL` run in-process through go-git, and card 12 reads config and reed's record "as today" with no recorded exception.
- Card 12 also pushes the records branch on the tent's request, while its pattern text calls the code-branch push the one push a tent requests.
- Card 16's sweep can remove a stage directory that card 7's `OpenHostGit` has made and not yet locked, since the directory is made before its lock is taken.

Focus questions settled as no defect:

- The records push names its branch: `PushBranch` with a given branch reads no HEAD for it, and the code side pushes the slug's own branch.
- The reset's HEAD, ancestor, origin-only and gitlink refusals are `fabriccore` rules with tier0 rows.
- The tier0 tests of cards 5 and 11 can be built from hand-written layouts, since `dotgit.Read` reads files only.
- Card 17's env words reach `InCodeStore` through `startTented`'s `env` prefix, and the recorded-run assertion fails an in-process fallback.
