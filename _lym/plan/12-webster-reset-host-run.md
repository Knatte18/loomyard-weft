# Card 12 — webster-reset-host-run

**Create:**
- `plan:internal/fabricengine#Fabric.RemoteOnlyCommitsOf` -> `func (f *Fabric) RemoteOnlyCommitsOf(branch, tip string) (originTip string, commits []string, err error)`
- `plan:internal/fabricengine#HostHeadOnOwn` -> `func HostHeadOnOwn(l *lymcwd.Location) (OwnBranch, error)`
- `plan:internal/fabricengine#HostResetOwnBranch` -> `func HostResetOwnBranch(l *lymcwd.Location, rec *Mutations, own OwnBranch, target string) error`
- `plan:internal/websterengine#LoadStateNoFollow` -> `func LoadStateNoFollow(websterDir string) (*State, error)`
- `plan:internal/websterengine#SaveStateNoFollow` -> `func SaveStateNoFollow(websterDir string, st *State) error`
- `plan:internal/webstercli#hostResetFixture` -> `type hostResetFixture struct`
- `plan:internal/webstercli#newHostResetFixture` -> `func newHostResetFixture(t *testing.T) *hostResetFixture`
- `plan:internal/webstercli#ResetForTent` -> `func ResetForTent(location *lymcwd.Location, batch int) (json.RawMessage, error)`
- `plan:internal/webstercli#websterCLI.reset` -> `func (c *websterCLI) reset(cmd *cobra.Command, target websterengine.ResetTarget, batch int) error`
- `plan:internal/webstercli#websterCLI.resetTented` -> `func (c *websterCLI) resetTented(cmd *cobra.Command, target websterengine.ResetTarget, batch int) error`
- `plan:internal/webstercli#TestResetForTent_MovesOnlyTheOwnBranch` -> `func TestResetForTent_MovesOnlyTheOwnBranch(t *testing.T)`

**Edit:**
- `internal/fabricengine#Fabric.RemoteOnlyCommits`
- `internal/websterengine#Geometry`
- `internal/websterengine#reportHeadSHA`
- `internal/webstercli#websterCLI`
- `internal/webstercli#websterCLI.resetCmd`
- `PATTERN.md`
- `pattern/PATTERN-tent-exits.md`

**Uses:**
- `internal/websterengine#PlanReset`
- `internal/websterengine#LoadState`
- `internal/webstercli#RunAndSync`
- `internal/webstercli#websterCLI.runTented`
- `internal/fabricengine#Fabric.moveRemoteTaskBranch`
- `plan:internal/fabricengine#OwnBranch`
- `plan:internal/fabricengine#OpenHostGit`
- `plan:internal/fabricengine#HostGit.ResetMoving`
- `plan:internal/fabricengine#ResetMoveOptions`
- `plan:internal/fabricengine#ReadTentFile`
- `plan:internal/fabricengine#WriteTentFile`
- `plan:internal/fabricengine#Topology.PairOwnBranch`
- `plan:internal/shuttleengine#Runner.RunKindWith`
- `plan:internal/strandbroker#KindWebsterReset`
- `plan:internal/tenting#InCodeStore`
- `plan:internal/testkit/tenterkit#Install`
- `plan:internal/testkit/tenterkit#Approve`
- `internal/fabricengine/doc.go`
- `internal/websterengine/doc.go`
- `internal/webstercli/doc.go`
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
- calls `fabricengine.HostHeadOnOwn` before it plans: the own branch from the slug (`PairOwnBranch`), and the admin dir's `HEAD` read with `ReadTentFile`, refusing unless it is `ref: refs/heads/<own>`, naming `git switch <own>` in the worktree as the way forward;
- loads `state.json` with `LoadStateNoFollow`, which resolves `websterengine.Dir`'s directory on the host and reads the file with `fabricengine.ReadTentFile`, and plans with the geometry's new `NoFollow` field set;
  `Geometry` gains `NoFollow bool`, false in every geometry built today, and `reportHeadSHA` reads it from the `geom` it already takes, so its signature and its caller `resolveResetSHA` stay:
  with `NoFollow` it reads the batch report's bytes with `fabricengine.ReadTentFile` and parses them with the parser `ParseReport` runs, which gains a bytes entry if it has none, `ParseReport` delegating to it;
  `PlanReset` still refuses a target that is no ancestor of HEAD and checks the report head against the batch start;
- performs the move with `HostResetOwnBranch` in place of `ResetPairCode`; every later step (clearing the pre-fix head, the records sync and push) runs as today under the state lease the host run takes,
  and `state.json` is saved with `SaveStateNoFollow`, which writes it with `fabricengine.WriteTentFile` into the host-resolved directory.
  The state lease and webster's other locks are files `internal/lock` opens without truncating, so a link the tent plants there redirects no content write; that is this card's bound on the lock files.
`HostResetOwnBranch` refuses a target that is not an ancestor of `own.Tip`, read by the ref's name, since `PlanReset` read HEAD, which the tent can move after the check;
it reads origin's tip of the own branch by name with `RemoteOnlyCommitsOf(own.Name, own.Tip)`, the own-branch form of `RemoteOnlyCommits`, which now delegates to it with the branch and tip it reads from HEAD;
it refuses when origin's branch holds commits the own tip lacks, naming them, with the operator's way forward from a host shell: a `git merge --strategy ours` of origin's branch in the worktree, unless those commits may be another session's, then `lym webster reset --to report-head`; never the in-worktree merge, which the shim refuses;
then `HostGit.ResetMoving(rec, own, target, ResetModeHard, ResetMoveOptions{Push: true, PushLease: <the origin tip it read>})` takes the push round and remote-refs locks,
pushes origin's branch to target leased on that tip under them (skipped when origin holds no such branch or push skip is set), moves the branch by compare-and-swap from `own.Tip` and resets the index and the worktree, before it releases the locks,
so the background pusher cannot push the old tip back between the push and the swap; an origin that moved after the check fails the lease with nothing local changed.
It passes no floor, so the host reads no origin for containment and does not refuse the rewind (the parent's ruling): it is the one host run that may rewind below the pushed tip, as `lym webster reset` does outside a tent today, and it keeps its own origin check above.
Any other refusal names the operator's `lym webster reset --to report-head` from a host shell.

**Pattern.** `PATTERN-tent-exits` changes as the decision record's `## PATTERN changes` declares; `PATTERN.md`'s entry line becomes:

```
- `PATTERN-tent-exits` — Reaching outside from a tent: network only via tenter's proxy, routes holding credentials; no lym credential readable but one an older lym writes mid-session; Slack within creel's daily budget, no mail to untented strands; no GitHub write but the host's `webster-reset` push. (test) — [background](pattern/PATTERN-tent-exits.md)
```

`pattern/PATTERN-tent-exits.md`'s opening paragraph, which says a tented program writes to no GitHub repository, names the exception too, and its GitHub writes section names the one exception, the host's leased `webster-reset` push of the caller's own branch, the one push a tent requests and the one that can rewind origin's branch,
and its refusal when origin's branch holds commits that branch lacks; its Held by line adds `TestResetForTent_MovesOnlyTheOwnBranch`.

**Test.** `newHostResetFixture`, beside `newResetFixture` in the package's tests, builds a hub with `hubforge` whose pair's code store has an origin holding the pair's branch,
commits a batch on the pair's branch, and seeds `state.json` with batch 1 begun at its start commit and that batch's report naming its head, as `ResetForTent` reads them; `hostResetFixture` holds the location, the start and head commits and the origin's path.
`TestResetForTent_MovesOnlyTheOwnBranch`, tier1, approves the host-git policy with `tenterkit` (not parallel) on that fixture, and asserts as rows:
the run moves origin's branch and the own branch to the report head and resets the worktree;
with origin's branch holding a commit the own branch lacks it refuses naming that commit, with origin and the branch unchanged;
with the worktree's HEAD on another branch it refuses naming `git switch`, that branch unmoved;
and, with `LYM_TENTED` and `LYM_CODE_STORE` set and the test holding the state lease (`AcquireStateMutation`), `lym webster reset --to start` refuses within the row's deadline, naming the host shell, so a verb that took the lock first would block and fail the row.
It adds nothing to a tier0 run.

**ImpactSummary:** `resetCmd`'s body moves into `reset` and gains two branches only a tented code-store caller or `ResetForTent` takes; `RemoteOnlyCommits` keeps its answers through the delegate, and its one caller, `moveRemoteTaskBranch`, is unchanged.

**Commit:** 12: Run Master's report-head reset on the host on the own branch
