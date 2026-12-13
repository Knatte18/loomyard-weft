# Card 12 — webster-reset-host-run

**Create:**
- `plan:internal/fabricengine#remoteOnlyCommitsOf` -> `func remoteOnlyCommitsOf(repo *gitrepo.Repo, dir, branch, tip string) (originTip string, commits []string, err error)`
- `plan:internal/fabricengine#HostHeadOnOwn` -> `func HostHeadOnOwn(l *lymcwd.Location) (OwnBranch, error)`
- `plan:internal/fabricengine#HostResetOwnBranch` -> `func HostResetOwnBranch(l *lymcwd.Location, rec *Mutations, host *HostGit, own OwnBranch, target string) error`
- `plan:internal/websterengine#LoadStateNoFollow` -> `func LoadStateNoFollow(websterDir string) (*State, error)`
- `plan:internal/websterengine#SaveStateNoFollow` -> `func SaveStateNoFollow(websterDir string, st *State) error`
- `plan:internal/websterengine#NewWrappedGit` -> `func NewWrappedGit(wrap gitexec.Wrap) Git`
- `plan:internal/websterengine#NoFollowEngines` -> `func NoFollowEngines(engines AuditEngines) AuditEngines`
- `plan:internal/websterengine#AcquireStateMutationNoFollow` -> `var AcquireStateMutationNoFollow = runplan.AcquireStateMutationNoFollow`
- `plan:internal/runplan#AcquireStateMutationNoFollow` -> `func AcquireStateMutationNoFollow(scratchDir string) (*lock.FileLock, error)`
- `plan:internal/shuttleengine/claudeengine#Claude.AuditForksNoFollow` -> `func (c *Claude) AuditForksNoFollow(sessionID, workdir string) (shuttleengine.ForkAudit, error)`
- `plan:internal/webstercli#hostResetFixture` -> `type hostResetFixture struct`
- `plan:internal/webstercli#newHostResetFixture` -> `func newHostResetFixture(t *testing.T) *hostResetFixture`
- `plan:internal/webstercli#hostResetMovedHook` -> `var hostResetMovedHook atomic.Pointer[func()]`
- `plan:internal/webstercli#pushHostResetRecords` -> `func pushHostResetRecords(loc *lymcwd.Location, runID string) func() error`
- `plan:internal/webstercli#ResetForTent` -> `func ResetForTent(location *lymcwd.Location, batch int) (json.RawMessage, error)`
- `plan:internal/webstercli#websterCLI.reset` -> `func (c *websterCLI) reset(cmd *cobra.Command, target websterengine.ResetTarget, batch int) error`
- `plan:internal/webstercli#websterCLI.resetTented` -> `func (c *websterCLI) resetTented(cmd *cobra.Command, target websterengine.ResetTarget, batch int) error`
- `plan:internal/webstercli#TestResetForTent_MovesOnlyTheOwnBranch` -> `func TestResetForTent_MovesOnlyTheOwnBranch(t *testing.T)`

**Edit:**
- `internal/fabricengine#Fabric.RemoteOnlyCommits`
- `internal/fabricengine#PushPairAnchored`
- `internal/fabricengine#SyncOptions`
- `internal/fabricengine#pushJob.readSide`
- `internal/fabricengine#pushCheckout`
- `internal/fabriclayout#PairPush`
- `internal/pairteardown#RunPush`
- `internal/pairteardown#PushRun`
- `internal/websterengine#Geometry`
- `internal/websterengine#Git`
- `internal/websterengine#realGit`
- `internal/websterengine#dirtyTrackedPaths`
- `internal/websterengine#PlanReset`
- `internal/websterengine#reportHeadSHA`
- `internal/websterengine_test#fakeGit`
- `internal/webstercli#websterCLI`
- `internal/webstercli#websterCLI.resetCmd`
- `PATTERN.md`
- `pattern/PATTERN-tent-exits.md`

**Uses:**
- `internal/websterengine#LoadState`
- `internal/websterengine#loadRunWrites`
- `internal/webstercli#RunAndSync`
- `internal/webstercli#websterCLI.runTented`
- `internal/webstercli#pushPairRecords`
- `internal/fabricengine#Fabric.moveRemoteTaskBranch`
- `internal/gitrepo#Repo.PushBranch`
- `plan:internal/fabriccore#HostResetHeadRefusal`
- `plan:internal/fabriccore#HostResetRefusal`
- `plan:internal/fabriccore#HostRecordsPushRefusal`
- `plan:internal/fabricengine#OwnBranch`
- `plan:internal/fabricengine#OpenHostGit`
- `plan:internal/fabricengine#HostGit.Wrap`
- `plan:internal/fabricengine#HostGit.ResetMoving`
- `plan:internal/fabricengine#ResetMoveOptions`
- `plan:internal/fabricengine#Fabric.UseHostRecords`
- `plan:internal/fabricengine#refuseLinkedGitFiles`
- `plan:internal/fabricengine#refuseLinkedRecordsGitFiles`
- `plan:internal/gitrepo#CommonDirLockFiles`
- `plan:internal/fabricengine#ReadTentFile`
- `plan:internal/fabricengine#WriteTentFile`
- `plan:internal/fabricengine#Topology.PairOwnBranch`
- `plan:internal/fsx#OpenBelow`
- `plan:internal/lock#AcquireWriteLockNoFollow`
- `plan:internal/lock#TryAcquireWriteLockNoFollow`
- `plan:internal/shuttleengine#Runner.RunKindWith`
- `plan:internal/strandbroker#KindWebsterReset`
- `plan:internal/tenting#InCodeStore`
- `plan:internal/testkit/lymbin#InstallTenter`
- `plan:internal/testkit/lymbin#ApproveTenter`
- `internal/fabricengine/doc.go`
- `internal/websterengine/doc.go`
- `internal/webstercli/doc.go`
- `internal/runplan/doc.go`
- `internal/shuttleengine/claudeengine/doc.go`
- `internal/fabriclayout/doc.go`
- `internal/pairteardown/doc.go`
- `internal/battencli#TestWire_EverySeamFilled`
- `internal/loomcli#TestWire_BeamRecipe`
- `internal/loomcli#TestWire_DarnRecipe`
- `internal/loomcli#TestWire_EverySeamFilled`
- `internal/loomcli#TestWire_SamplerRecipe`
- `internal/testkit/envkit#TestFullEnv_FillsEverySeam`
- `internal/testkit/envkit#TestNilSeams_ReportsExactPaths`
- `internal/testkit/envkit#TestNilSeams_SkipsNilLegalPaths`

**After:**
- `7-fabricengine-host-git-verbs`
- `8-fabricengine-host-merge-steps`
- `10-strandbroker-host-kinds`
- `11-tent-code-store-env`

**Intent:**
Master's `lym webster reset --to report-head --batch <NN>` inside a tent, run on the host as the `webster-reset` gated kind on the own branch (D10).

**In the tent.** `resetCmd`'s RunE body moves into `reset`, unchanged, and RunE first checks `tenting.InCodeStore(c.geom.WorktreeRoot)`: inside a tent on the hub's code store it calls `resetTented` before `AcquireStateMutation` or any other webster lock, and reads and writes no webster state itself.
`resetTented` refuses every target but `report-head`, naming the operator's reset from a host shell; otherwise it calls `c.runner.RunKindWith(KindWebsterReset, c.worktreeName, GatedArgs{Batch: batch})`
and prints the host's envelope as its own, a refusal on the host coming back as the reset's own refusal, as `runTented` prints webster's run.
A runner that is not brokered refuses, naming the host shell.

**On the host.** `ResetForTent(location, batch)` wires the webster CLI for location as `RunAndSync` does, with the new `websterCLI` field `hostReset` set, runs `reset` for `report-head` and batch into a buffer, and answers the envelope, a failed exit as an error carrying it.
With `hostReset` set, `reset`:
- calls `fabricengine.HostHeadOnOwn` first: the own branch from the slug (`PairOwnBranch`), and the admin dir's `HEAD` read with `ReadTentFile`, returning `fabriccore.HostResetHeadRefusal`'s refusal;
- opens a `HostGit` with `OpenHostGit`, deferring its `Close`, which refuses a missing or unapproved policy, and sets the geometry's `Git` to `NewWrappedGit(host.Wrap())` and its new `NoFollow` field;
- takes the state lease with `AcquireStateMutationNoFollow`;
- loads `state.json` with `LoadStateNoFollow`, which resolves `websterengine.Dir`'s directory on the host and reads the file with `fabricengine.ReadTentFile`;
- plans with a `Branch` that answers `own.Name` and no `ParentBranch`, since the branch from the slug is never the parent's and the origin record lies in the records worktree; it reads no parent branch for the move either;
- performs the move with `HostResetOwnBranch`, handed that `HostGit`, in place of `ResetPairCode`, then calls `hostResetMovedHook` when one is set, a test seam that is nil in production;
- saves `state.json` with `SaveStateNoFollow`, which writes it with `fabricengine.WriteTentFile` into the host-resolved directory;
- syncs the records through a fabric opened and handed the `HostGit` and the own branch with `UseHostRecords` (card 8), so the commit's probes of the code worktree's index run confined, its HEAD probe reads the own branch's ref, the records lock, the merge record read and the correspondence index follow no link, and the commit starts no detached push;
- pushes the records side alone.

**Confined git.** Every git child of the plan, the move and the records sync that reads the worktree or its index runs under the host-git policy (D7).
`Git` gains `TrackedChangesFromHead(worktree string) ([]string, error)`, which `PlanReset` calls through `dirtyTrackedPaths`, so that function takes the geometry's `Git` rather than calling `gitexec.Run`; `realGit` answers it as today, and `fakeGit` gains it.
`NewWrappedGit` answers a `Git` whose every method starts git through wrap, with `gitexec.RunWrapped` and `gitrepo.NewConfined`.
A confined handle wraps git processes alone, and `gitrepo` answers some reads in-process through go-git, which would follow a link in the admin dir unconfined:
every method whose `realGit` form reads that way, `HeadSHA` and `SHAExists` among them, asks git instead, through `gitexec.RunWrapped`.

**Tent-writable files.** `Geometry` gains `NoFollow bool`, false in every geometry built today. With it set:
- `PlanReset` probes `run.lock` with `lock.TryAcquireWriteLockNoFollow` below `ScratchDir`;
- `reportHeadSHA` reads it from the `geom` it already takes, so its signature and its caller `resolveResetSHA` stay: it reads the batch report's bytes with `fabricengine.ReadTentFile` and parses them with the parser `ParseReport` runs, which gains a bytes entry if it has none, `ParseReport` delegating to it;
- the state lease is taken with `AcquireStateMutationNoFollow`, and `state.json` takes no `.lock` of its own, since every write is a rename under the lease.
The session transcripts `loadRunWrites` audits are written by the tent too: `ResetForTent` sets the CLI's engines to `NoFollowEngines`, whose engines audit through `AuditForksNoFollow` and which refuses an engine that has none, naming the host shell.
`AuditForksNoFollow` is Claude's audit with every transcript, meta file and subagents directory opened with `fsx.OpenBelow` below the config directory it resolves.
The run's evidence bases are read from git and `state.json`, and open no file of their own.
Module configuration, read by the run's wiring, and reed's record, read by the wiring and by `PlanReset`'s live-recovery check, are read as the `webster` gated kind's host run reads them today.

`HostResetOwnBranch` reads whether target is an ancestor of `own.Tip`, read by the ref's name, since `PlanReset` read HEAD, which the tent can move after the check;
it reads origin's tip of the own branch by name with `remoteOnlyCommitsOf`, which holds the origin read of `RemoteOnlyCommits` (`ls-remote`, fetch, `rev-list`) over a repo and a directory it is given;
it makes the origin check itself and answers empty with no origin remote, as that read does today;
`RemoteOnlyCommits` keeps its origin check ahead of its HEAD reads and delegates with `f.code` and the branch and tip it reads from HEAD.
The whole read runs on the `HostGit`'s common-dir handle, so no ref is updated with the caller's admin dir as git dir (D7),
and the fetch passes `--no-write-fetch-head`.
Before it, `refuseLinkedGitFiles` runs on the common dir over `logs/refs/remotes/origin` and `CommonDirLockFiles`.
It hands both reads to `fabriccore.HostResetRefusal` and returns its refusal, deciding nothing itself;
then `HostGit.ResetMoving(rec, own, target, ResetModeHard, ResetMoveOptions{Push: true, PushLease: <the origin tip it read>})` takes the push round and remote-refs locks,
pushes origin's branch to target leased on that tip under them (skipped when origin holds no such branch or push skip is set), moves the branch by compare-and-swap from `own.Tip` and resets the index and the worktree, before it releases the locks,
so the background pusher cannot push the old tip back between the push and the swap; an origin that moved after the check fails the lease with nothing local changed.
It passes no floor, so the host reads no origin for containment and does not refuse the rewind (the decision record's added entry "ResetMoving takes its floor from the caller"):
it is the one host run that may rewind below the pushed tip, as `lym webster reset` does outside a tent today, and it keeps its own origin check above.
Any other refusal names the operator's `lym webster reset --to report-head` from a host shell.

**The records push.** `pushResetRecords`' push goes through `PushPairAnchored`, which pushes the branch the code worktree's HEAD names and the branch the records worktree's HEAD names,
so the tent could have the host push another task's branch from either side.
`PairPush` and `RunPush` gain `RecordsBranch string`, which `PushRun` passes on.
When it is non-empty, `PushPairAnchored` pushes that records branch alone:
- it leaves the code side out and reads nothing of the code worktree's HEAD, and `PushRun` derives no `CodeCeiling`, whose derivation reads the code worktree;
- it reads the branch the records HEAD names and returns `fabriccore.HostRecordsPushRefusal`'s refusal with nothing pushed;
- before it takes any lock it returns `refuseLinkedRecordsGitFiles`' refusal with nothing pushed;
- the push takes its branch from `RecordsBranch`, never from HEAD:
  `SyncOptions` gains the unexported `branch`, which `pushJob.readSide` takes in place of `CurrentBranch`,
  and `pushCheckout` with no ceiling sends the branch it is given with `PushBranch("", branch, ns)` (with a ceiling `PushCommit` names it already),
  which for every other caller is the branch HEAD names, as `PushRebaseFree` sends today;
- a rejected push is not replayed, since the replay and its push follow HEAD: the records side's retry answers `errOriginAhead`,
  so the failure is recorded and the pair's next push outside a host run replays it.
  With no replay, no takeover entry is read and none handed over, a hand-over pushing the branch the code worktree's HEAD names.

`pushHostResetRecords` reads the own branch with `PairOwnBranch` and is `pushPairRecords`' push with `RecordsBranch` set to `fabriclayout.RecordsBranchName(own.Name)`;
`ResetForTent` sets it as the CLI's `pushRecords`, and a refused or failed push is reported in `push_error`.
The own branch's origin ref already moved with D10's leased push.
Bound: the push's upstream read and origin lookup still follow the records HEAD, so a HEAD switched after the check can skip or repeat the push, misname its failed-push record,
or send the named branch where the flow would hold it back, recreating it on origin after origin dropped it; it never changes which branch is sent.
Bound: a code push that flags itself while this push holds the lock waits for the pair's next push.
Bound: git runs unconfined for the records sync's commit and the records push.
Both create no reflog and refuse a linked git or lock file before they start (card 8's check),
but the tent can plant a link between that check and the open, and a reflog that exists as a regular file still takes an entry.

**Pattern.** `PATTERN-tent-exits` changes as the decision record's `## PATTERN changes` declares; `PATTERN.md`'s entry line becomes:

```
- `PATTERN-tent-exits` — Reaching outside from a tent: network only via tenter's proxy, routes holding credentials; no lym credential readable but one an older lym writes mid-session; Slack within creel's daily budget, no mail to untented strands; no GitHub write but the host's `webster-reset` push. (test) — [background](pattern/PATTERN-tent-exits.md)
```

`pattern/PATTERN-tent-exits.md`'s opening paragraph, which says a tented program writes to no GitHub repository, names the exception too, and its GitHub writes section names the one exception, the host's leased `webster-reset` push of the caller's own branch, the one push a tent requests and the one that can rewind origin's branch,
and its refusal when origin's branch holds commits that branch lacks; its Held by line adds `TestResetForTent_MovesOnlyTheOwnBranch`.

**Test.** `newHostResetFixture`, beside `newResetFixture` in the package's tests, builds a hub with `hubforge` whose pair's code store has an origin holding the pair's branch and a second branch,
commits a batch on the pair's branch, and seeds `state.json` with batch 1 begun at its start commit and that batch's report naming its head, as `ResetForTent` reads them, and a Master session with its transcript under a config directory in the test's HOME;
The records store's origin holds the pair's records branch and a second records branch.
`hostResetFixture` holds the location, the start and head commits and the two origins' paths.
`TestResetForTent_MovesOnlyTheOwnBranch`, tier1, approves the host-git policy with `lymbin.ApproveTenter` (not parallel) on that fixture, and asserts as rows:
the run moves origin's branch and the own branch to the report head and resets the worktree;
with HEAD switched to the second branch, holding an unpushed commit, after the move (through `hostResetMovedHook`), that branch's ref on origin is unchanged;
with the records HEAD switched to the second records branch after the move, through the same hook, that branch's ref on the records origin is unchanged and the envelope carries `push_error`;
with the admin dir's `FETCH_HEAD` a symlink to a file outside the worktree, the reset leaves that file unchanged;
with origin's branch holding a commit the own branch lacks it refuses naming that commit, with origin and the branch unchanged;
with the worktree's HEAD on another branch it refuses naming `git switch`, that branch unmoved;
with the batch report replaced by a symlink it refuses, and with the Master session's transcript replaced by a symlink it refuses, the branches unchanged in both;
and, with `LYM_TENTED` and `LYM_CODE_STORE` set and the test holding the state lease (`AcquireStateMutation`), `lym webster reset --to start` refuses within the row's deadline, naming the host shell, so a verb that took the lock first would block and fail the row.
It adds nothing to a tier0 run.

**ImpactSummary:** `resetCmd`'s body moves into `reset` and gains branches only a tented code-store caller or `ResetForTent` takes; `Git` gains one method, which `realGit` and `fakeGit` implement; `PushPairAnchored` changes only for a push naming a `RecordsBranch`, which no current caller sends; `pushCheckout` now names the branch HEAD names rather than leaving git's caller to read it; `RemoteOnlyCommits` keeps its answers through the delegate and no longer writes `FETCH_HEAD`, and its one caller, `moveRemoteTaskBranch`, is unchanged.

**Commit:** 12: Run Master's report-head reset on the host on the own branch
