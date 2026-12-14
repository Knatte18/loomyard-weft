## Batch 01-lymdirs-host-dirs, attempt 1

- No main reaches RunWrapped, StopReflogs, HostGitConfigDir, ForHostGit, HostGitRefusal or Confinement.Wrap yet.
  TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain is skipped by the card and batch gates and was not run;
  expect it to fail on whichever of these still lacks a caller when the plan-level verify runs it.
- `git config` starts unconfined, so through RunWrapped it gets no hooks directory, overrides or reflog switch.
  Card 2's hooks-directory test uses `git rev-parse --git-path hooks` instead of `git config --get core.hooksPath`.
- Under the freeze verb a wrapper's exit 125 surfaces as *gitexec.FreezeRefusedError, so check the policy's approval
  before the first wrapped git.
- tenting.Confinement.Wrap has gitexec.Wrap's shape; tenting.RefusedExitStatus and tenting.HostGitRefusal cover a
  refused start outside the verb.

Reads:
- `internal/gitexec/wrapped.go`: Wrap type and RunWrapped
- `internal/gitexec/gitexec.go` lines 330-470: runSpawning and runAttempt, which take the wrap and apply the freeze verb
- `internal/tenting/hostgit.go`: PlaceholderStageDir, RefusedExitStatus, HostGitConfigDir, ForHostGit, HostGitRefusal, Confinement.Wrap
- `internal/tenting/hostgitpolicy/grants.yaml`: the shipped host git policy
- `internal/lymdirs/dirs.go` lines 233-249: BrokerRunDirName, LymHostDirName, TenterGitDirName
- `cmd/lym/testonlycode_linux_test.go` lines 32-66: the allowlist of functions no main reaches

## Batch 03-gitrepo-own-branch-plumbing, attempt 1

- A handle from NewConfined refuses every remote subcommand (RunWrapped does), so fetch, push and ls-remote need a New or NewAtGitDir handle.
- Through a wrap, a successful Repo.run answers an empty stderr.
- ReadTreeMove runs `update-index -q --refresh` first, so a file with changed timestamps alone does not refuse the move; the card named only read-tree.
- UpdateRefFrom answers ErrRefMoved only for git's "cannot lock ref ... but expected"; a ref deleted since it was read is a plain *gitexec.GitError.
- IndexGitlinks with an empty pathspec list covers the whole index, while StageIntoIndex with one stages nothing.
- TryHoldPushRound and TryHoldRemoteRefs both pass the pause gate.
- CommonDirLockFiles answers the remote-refs lock, the push round lock and the push round directory, not lym-push.lock.
- The gitrepo boundary guard does not count gitexec.RunWrapped calls, so it would not see one written outside the runners.
- No main reaches the new gitrepo constructors and methods yet; TestTestOnlyCode was skipped by the gates.

Reads:
- `internal/gitrepo/ownbranch.go`: UpdateRefFrom, index and tree plumbing, IndexStage, MergeTreeResult, leased push under held locks, CommonDirLockFiles
- `internal/gitrepo/gitrepo.go` lines 42-180: Repo fields, NewConfined, NewAtGitDir and the four runners' wrap branches
- `internal/gitrepo/remoterefslock.go` lines 40-105: HoldRemoteRefs, TryHoldRemoteRefs and the shared try-lock helper

## Batch 06-fabriccore-own-branch-rules, attempt 1

- The host-run rules are in internal/fabriccore/hostrun.go; OwnBranchVerdict, PairBranchOwn and FieldPairOwnNames are in pairbranch.go.
- fabricengine's pair-branch reader has no case for FieldPairOwnNames yet; whoever runs PairBranchOwn must fill OwnNames with the PairBranchNames that exist locally.
- HostResetHeadRefusal takes the raw HEAD file content and trims surrounding whitespace itself.
- The gate runs a comment lint whose fixer rewords doc comments that wrap mid-sentence, so re-read a new file after the gate and before committing.

Reads:
- `internal/fabriccore/hostrun.go`: merge-record, conclude, reset-floor, stage, parent, HEAD, reset, records-push, fast-forward, message and linked-file rules
- `internal/fabriccore/pairbranch.go`: pair branch modes, fields, facts, PairBranchRule, OwnBranchVerdict and PairBranchVerdict
- `internal/fabricengine/pairbranch.go` lines 60-130: runPairBranch and the pair-branch snapshot reader

## Batch 07-fabricengine-host-git-verbs, attempt 1

- No main reaches OpenHostGit, the HostGit verbs, PairOwnBranch, SweepHostStageDirs, ReadTentFile or WriteTentFile until cards 8, 12 and 16 call them.
  TestTestOnlyCode was skipped by the card and batch gates.
- The farm machine lacks the Landlock ABI, so the tier1 host-git test skips there and the gate re-runs it locally, where every subtest passed.
  A test that needs an approved tenter policy behaves the same way (lymbin.InstallTenter, then lymbin.ApproveTenter).
- destroy.go's ratchet entry is 2837; it may only shrink.
- cmd/lym/uncontainedwrite_test.go gained an allowlist entry for hostgit.go.
- fabricengine tests have a builder call cap, so the new test calls the package's syncGit helper rather than gitkit.
- ResetInPlace writes a detached HEAD in soft mode too, as D7 says; Stage with no pathspecs does nothing.
- Beyond the card: fsx.SetModTime, so the index copy and the replaced index keep the source's mtime for git's racy-entry check.
  removeStageDir also removes the stage directory's lock file.
  pairBranchReader now reads FieldPairOwnNames.
- The SetHostStageHook hook runs after the add, so it sees the index copy and not git's lock file.
- ResetMoving's push skip is EnvSyncOptions().SkipPush.

Reads:
- `internal/fabricengine/hostgit.go`: OwnBranch, PairOwnBranch, ResetMode, HostGit with Open, Close, Wrap, Commit, ResetMoving, ResetInPlace and Stage
- `internal/fabricengine/tentfile.go`: ReadTentFile and refuseLinkedGitFiles
- `internal/fabricengine/destroy.go` lines 1610-1830: moveOwnRef, the merge state removal, removeTentFile, WriteTentFile, replaceIndex, SweepHostStageDirs, pushOwnBranchLeased (approximate span; search for moveOwnRef)
- `internal/fsx/below_linux.go`: OpenBelow, RenameBelow, RemoveBelow, SetModTime
- `internal/testkit/lymbin/tenter_linux.go`: InstallTenter and ApproveTenter

## Batch 08-fabricengine-host-merge-steps, attempt 1

- No main reaches HostMergeIn, HostMergeStage, HostMergeContinue, HostMergeAbort or UseHostRecords until card 13 calls them.
  TestTestOnlyCode was skipped by the card and batch gates.
- Departure from card 8 (trailer on the commit): host rewrites of fabric-merge.json and the correspondence index
  keep undeclared keys, per PATTERN-tolerant-records. New state.EncodeOver encodes over the old bytes;
  a later card writing a tent-writable JSON record should use it (hostmerge.go has readTentJSON and writeTentJSON).
- A merge task's "parent branch" is the beam's parent (the prime's branch in the tests), not the beam's own branch.
- UseHostRecords makes Fabric.commit start no detached push and take the records lock through lockHostRecords,
  which refuses linked records git files. MergeStageResolved takes no lock, so it runs no such check.
- fabricengine's builder call cap is nearly full: add pairs through addBroadPairWith.
  installTenterInFreshHome (broadhostgit_linux_test.go) sets up tenter for a host-git test.

Reads:
- `internal/fabricengine/hostmerge.go`: HostMerge* entries, UseHostRecords, records-side no-follow helpers, lockHostRecords, the host runners
- `internal/fabricengine/merge.go` lines 90-230: runMerge, mergeRun.lock and mergeRun.reader with their host branches
- `internal/fabricengine/commit.go` lines 83-300: Fabric.commit, commitRead.lock and readWarpHead with their host branches
- `internal/fabricengine/broadhostmerge_linux_test.go`: host merge flow test, policy approval and plantLink

## Batch 09-broker-gated-args, attempt 1

- No main reaches Runner.RunKindWith or tenting.InCodeStore until cards 12 and 14 call them.
  TestTestOnlyCode was skipped by the card and batch gates.
- Card 10 admits the two kinds: GatedArgs carries Step, Paths and Batch, and Request has step, paths and batch.
- tentConfinement now always sets Env, at least LYM_WORKTREE, so every tented line carries an `env` word.
  A test that pins a tented line uses tentVars in internal/shuttleengine/tenter_test.go.
- TestLaunchInTenter is unchanged: it builds its Confinement by hand, so its lines gain no variable.
- The gate's comment lint rewords doc comments that wrap mid-sentence.

Reads:
- `internal/shuttleengine/brokered.go` lines 18-225: Broker interface, GatedArgs, ticket and result types, RunKind, RunKindWith, RunArbiter, Relaunch, joinResult
- `internal/strandbroker/request.go`: broker verbs, GatedKind and RelaunchKind constants, Request, Spec and Answer
- `internal/strandbroker/client.go` lines 35-70: Client's Start, StartKind, StartKindWith, StartArbiter, Relaunch, End and List
- `internal/tenting/hostgit.go` lines 25-75: CodeStoreEnv, WorktreeEnv, InCodeStore and HostGitConfigDir

## Batch 10-strandbroker-host-kinds, attempt 1

- RunRequest (the run's request.json) and BrokeredRun now carry Step, Paths and Batch; RunRequest is no longer comparable with ==.
- Kinds are strandbroker.KindFabricMerge and KindWebsterReset, steps MergeStepIn, MergeStepStage, MergeStepContinue and MergeStepAbort.
- The broker admits and spawns both kinds, but the runner has no case for them until card 13.
- The gate's comment lint splits doc comments that wrap mid-sentence.

Reads:
- `internal/strandbroker/request.go` lines 22-75: GatedKind constants, merge step constants, Request
- `internal/strandbroker/decidestart.go`: decideStart, gated body checks, admitGatedCaller, liveRunToJoin
- `internal/strandbroker/rundir.go` lines 34-60: RunRequest, the request file the host runner reads

## Batch 12-webster-reset-host-run, attempt 1

- `webstercli.ResetForTent` returns the reset's JSON envelope on failure too, beside an error whose text is the
  envelope's `error`. `resetTented` prints a recorded `Answer` as its own envelope and falls back to `Error`
  only when `Answer` is empty, so the host runner should record the envelope as the answer on both outcomes.
- `ResetForTent` does not call `gitexec.StopReflogs`; the host runner has to.
- No main reaches `ResetForTent` until card 13 calls it. TestTestOnlyCode was skipped by the card and batch gates.
- Beyond the card: `fsx.OpenDirBelow`, `runplan.ParseReportData`, `fabricengine/hostreset.go`, and
  `pushCheckout` moved to `fabricengine/pushcheckout.go` (pushclassified.go's ratchet entry is now 1087).
- websterengine's git helpers that both `Git` forms share now take a `gitRunner`.
- The farm machine lacks Landlock, so `TestResetForTent_MovesOnlyTheOwnBranch` skips there and the gate
  re-runs it locally, where every row passed.

Reads:
- `internal/webstercli/reset.go`: resetCmd, reset, resetTented, hostResetMovedHook, ResetForTent and the records pushes
- `internal/fabricengine/hostreset.go`: HostHeadOnOwn and HostResetOwnBranch
- `internal/fabricengine/pushanchored.go` lines 200-420: PushPairAnchored, with the records-only push of PairPush.RecordsBranch
- `internal/webstercli/hostreset_test.go`: a tier1 flow test of the host reset with tenter approval, origins and a planted transcript

## Batch 13-broker-run-host-kinds, attempt 1

- Departure from card 14 (trailer on the fix commit): fabriccli does not import creelcli, since creelcli's tests reach
  fabriccli through hubforge. cmd/lym calls fabriccli.InstallBrokerDial(creelcli.BrokerDial); a test that runs a tented
  merge step in process has to install a dial first.
- TestSmokeTentedMergeTaskRunsItsStepsOnTheHost (tier2) passed with `--tier 2 --host local`; on the farm host it skips,
  so a farm run does not cover it. No card or batch gate runs it.
- TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain was skipped by the card and batch gates and was not run.
- The tent's guard in `lym fabric` runs only when the command is mounted under a parent, as the role guard does,
  so configcli's in-process `sync` is not refused inside a tent.
- Beyond the cards: the guard resolves the cwd to its worktree root, and a records sibling to its code worktree;
  a tented `merge --continue -m` refuses, since the request carries no message; a tented merge-in keeps the in-flight warning.
- A tented merge step's envelope carries an empty mutation record and no "refusal" or "unresolved" field.
- The host runner's per-operation log line is written by runBrokered, not inside the two declared functions,
  whose signatures carry no starter.

Reads:
- `internal/loomcli/brokerrun.go` lines 89-230: runBrokered's kind switch, runBrokeredFabricMerge, runBrokeredWebsterReset and logHostOperation
- `internal/fabriccli/tented.go`: the in-tent code-store refusal, InstallBrokerDial and the tented merge step
- `internal/fabriccli/weft_verbs.go` lines 60-80: the fabric root's pre-run, where the tent guard runs before the role guard
- `internal/creelcli/smoke_broker_hostruns_test.go`: the tier2 rig for further pairs' strands and tented gated calls, and the end-to-end test
- `internal/creelcli/smoke_broker_test.go` lines 85-260: brokerHub, newBrokerHub and approveTenter
