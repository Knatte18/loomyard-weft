```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes with a concrete case.

**Cases run**

- `Bolt.Commit` (bolt.go:41):
  - SkipGit returns nothing. Correct.
  - Outside a tent, the route is nil and it calls `commitWeftAt`. Correct.
  - Inside a tent with no uncommitted files, `commitBoardPaths` gets an empty list and returns `"", false`. Correct.
  - Inside a tent with no routes installed, it returns the `installedRoutes` error. Correct, and intended.
- `Bolt.CommitWritten`, tented: it takes the lock, runs write and sends the verdict's paths. The host takes no lock, so it does not deadlock. Correct.
- `Bolt.CommitPathsHeld`, tented with a path that is neither on disk nor in HEAD: the stage list is empty and it returns `"", false`. Correct.
- `commitBoardPaths`: with route nil it calls `StageAndCommit`. With a route and empty paths it returns nothing. With a route and a host answer of `""`, it returns committed false. Correct.
- `PullThenCommitWritten`, tented:
  - A host skip returns `Skipped` with nothing written. Correct.
  - A host error is returned. Correct.
  - Otherwise it takes the write lock and runs `commitWrites` with the route. The pull holds no lock while it waits on the host. Correct.
- `Bolt.Pull`, tented, returns the route's skip and detail. Correct.
- `ReadHostBoltFacts`:
  - Detached HEAD (HeadRef empty) gives an `OwnRefusal`, which decideGit turns into `RuleGitOwnBranch`. Correct.
  - Unborn branch (HeadCommit empty) gives an `OwnRefusal`. Correct.
  - Board commit with a nested repository under its pathspecs fills `Embedded`, which decideGit refuses. Correct.
- `RunHostBoltOperation`:
  - Commit error gives exit 1. Correct.
  - A pull that skips answers `Skip` and `SkipDetail` with exit 0. Correct.
  - An unknown kind gives exit 1. Correct.
- `runHostRecordsPull`:
  - Upstream equal to the tip returns nil. Correct.
  - No upstream gives an error, as `git pull --ff-only` also fails. Correct.
  - **Branch ahead of its upstream (local unpushed records commits): refused with an error. Wrong; see F1.**
  - Diverged branch is refused, as `--ff-only` also does. Correct.
  - Compare-and-swap lost gives `ErrRefMoved` with "run the lym verb again". Correct.
  - **`ReadTreeMove` failing for a reason other than an overwrite: the error says "would overwrite an uncommitted change". Misreported; see F2.**
  - Undo failing returns the joined error, and the branch is left moved. Reported, not swallowed. Acceptable.
- `PullWeft`:
  - Inside a tent on its own records worktree it routes. Correct.
  - On another pair's worktree it runs `f.records.Pull()`. Correct.
- `tentOwnPair`, `ownRecordsRoute`, `tentBoardRoute`:
  - Outside a tent they return nil. Correct.
  - An unresolvable `LYM_WORKTREE` gives a routed error, never an in-process write. Correct.
  - `BoardDir` equals `BoltDir` (`BoardDirName = BoltDirName`, hubpaths.go:33), so callers that build a Bolt from `BoardDir` match the route. Correct.
- `checkGitRequest`:
  - Board commit with allow-empty, no message or no pathspecs is refused. Correct.
  - A pull with any field is refused. Correct.
  - Pathspecs `../x` and `:magic` are refused. Correct.
- `decideGit` with board, records commit and pull ops:
  - The embedded-repository check runs before the own-branch check. Correct.
  - For a board op, `OwnName` equals `HeadRef` by construction, so the HEAD check always passes and the in-progress check still runs. Correct.
- `refuseEmbedded`:
  - A stage gets the stage wording. Correct.
  - A records or board commit gets "records commit" or "board commit" from the `ReplaceAll`. Correct.
- `Handler.gitFacts` and `runGit` for board ops: host is nil, the deferred Close is guarded, and the run goes through `RunHostBoltOperation`. Correct.
- `creelcli.askHostGit`:
  - A nonzero exit gives an error naming the op with the host's stderr. Correct.
  - `PullBoardOnHost` on an error returns an empty skip. Correct.

**Findings**

- **F1: BLOCKING, design.** Location: `internal/fabricengine/hostrecords.go:621-628` (`runHostRecordsPull`).
  - A tented `PullWeft` fails whenever the pair's records branch holds commits its upstream lacks, for example records commits the background pusher has not pushed yet. In process, `git pull --ff-only` succeeds in that case ("Already up to date").
  - The host checks `IsAncestor(own.Tip, upstream)` and refuses when it is false. That covers both "ahead" and "diverged", where `--ff-only` refuses only "diverged".
  - Effect: the unguarded `runWeftPull` (runners.go:393) fails its verb inside a tent. The guarded fast-forward (parenttips.go:420) logs a false failure.
  - Evidence: `gitrepo/pull.go:36-49` (in-process `pull --ff-only`) against hostrecords.go:621-628.
  - Fix: return nil, with nothing moved, when the upstream is an ancestor of `own.Tip`. Refuse only when neither side contains the other.
- **F2: LOW, design.** Location: `internal/fabricengine/hostrecords.go:635-641`.
  - Every `ReadTreeMove` failure is reported as "would overwrite an uncommitted change … commit or drop that change". A policy, I/O or index failure then names the wrong cause and the wrong way forward.
  - The wrapped `host.asRefusal(err)` keeps the real text, but the stated cause and way forward are wrong.

Tool calls:
1. `fabriclayout` `BoardDir`/`BoltDir` and the records `Pull()` grep: to check whether callers that build a Bolt from `BoardDir` match `tentBoardRoute`. Not in my context.
2. `pauserecord.Admit` and the `PullWeft` callers: Admit's semantics and who calls `PullWeft`. Not in my context.
3. `BoardDirName`/`BoltDirName` values and the type of `f.records`: to settle the `BoardDir` question.
4. `gitrepo/pull.go`: what in-process `PullWeft` does when the branch is ahead of or has no upstream, to compare with the host pull.
5. `runners.go` `runWeftPull` and `parenttips.go` fast-forward: how a failing `PullWeft` affects its callers.

I created no throwaway repository.
