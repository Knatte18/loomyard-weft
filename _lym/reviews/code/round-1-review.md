---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/hostrecords.go:111
    summary: The host records pull refuses a records branch that is ahead of its upstream, where the in-process git pull --ff-only it replaces succeeds, so a tented PullWeft fails whenever the pair holds unpushed records commits.
    fix: "In runHostRecordsPull, after the `upstream == own.Tip` check and before the `IsAncestor(own.Tip, upstream)` check, call `host.store.IsAncestor(upstream, own.Tip)`; when it reports true, return nil with nothing moved, as `git pull --ff-only` answers Already up to date. Keep the refusal for the case where neither side contains the other, and reword its text from \"holds commits its upstream lacks\" to name a branch that has diverged from its upstream. Update the doc comment of runHostRecordsPull (\"one that holds commits its upstream lacks\") and the bullet in pattern/PATTERN-tent-git-writes.md that reads \"one its upstream does not contain\" to say a branch diverged from its upstream."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/fabricengine/hubpull.go:98
    summary: Inside a tent the routed Bolt.Pull records nothing in env.rec, so runBoardPull sets Grew false and the hub pull reports the board side as up to date even when the host pull moved it.
    fix: "In runBoardPull, read the Bolt HEAD before and after the Pull with `headOrEmpty(env.reader, action.Path)` (coalesce.go, same package) and set Grew when either the record grew or the HEAD changed. Unverified: whether snapshotReader caches CurrentSHA per path; if it does, read the two HEADs with `gitrepo.New(action.Path).CurrentSHA()` instead."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/fabricengine/pushclassified.go:1017
    summary: The board entry's Seen names boltreplay and realign among the records-store writes to route, but a tented Bolt.Push retry still fetches the records store and runs replayBolt or realignBolt in process; the change description lists Bolt.Push as left out with no ruling.
    fix: "In retryBoltPush, call tentBoardRoute(boardDir) first; when it answers a route, replace the in-process fetch and replay with route.pull() and return deferred true when it answers a skip, so the push retries on the board the host brought up to date. Unverified: whether a tented push ever reaches the retry, since the tent's network exits may refuse the push before origin rejects it; if they always do, state that in the Bolt.PushRecorded doc comment and in the PATTERN-tent-git-writes section on board writes instead of routing."
  - id: F4
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/fabricengine/broadhostgitrequest_linux_test.go:414
    summary: No test reaches runHostRecordsPull's refusals or its undo, which moves the records branch back when the worktree move fails and so guards against a branch left ahead of its worktree.
    fix: "Extend the subtest ARecordsPullFastForwardsTheRecordsBranchAndKeepsUncommittedFiles, without adding a new test, with two assertions: first, with an uncommitted change to a tracked file that the pushed upstream commit also changes, the pull fails and recordsTip(t, recordsBranch) is still the tip before the pull, with the change still in the worktree; second, once F1 is fixed, with a local records commit above the upstream, the pull succeeds and moves nothing."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/hostrecords.go:125
    summary: Every ReadTreeMove failure is reported as a move that would overwrite an uncommitted change, so a policy, I/O or index failure names the wrong cause and way forward.
    fix: "In runHostRecordsPull, after the branch is moved back, word the error as a failed move of the records worktree's index and worktree with nothing moved, carrying host.asRefusal(err) for the cause, and name as way forward to commit or drop an uncommitted change it names, or otherwise run the lym verb again."
  - id: F6
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:106
    summary: The blast radius names only the board, but against an older daemon the diff also breaks a tented session's records pull, which PullWeft now sends as the unknown records-pull operation.
    fix: "Change the line to `**Blast radius:** tent`, naming the tented sessions whose board and records-store writes break if the change is wrong."
---

### [BLOCKING] Host records pull refuses a branch ahead of its upstream

**Location:** `internal/fabricengine/hostrecords.go:111`

**Issue:** `runHostRecordsPull` refuses whenever `IsAncestor(own.Tip, upstream)` is false.
That covers a branch that is only ahead of its upstream, which happens whenever a records commit has not been pushed yet.
The in-process route, `gitrepo.Repo.Pull` (`internal/gitrepo/pull.go:36`), runs `git pull --ff-only`, which succeeds there.
So the unguarded weft pull in `runners.go:393` fails its verb inside a tent, where it worked before.

### [MEDIUM] Hub pull reports a routed board pull as up to date

**Location:** `internal/fabricengine/hubpull.go:98`

**Issue:** `runBoardPull` sets `Grew` from `env.rec.Len()`.
The routed `Bolt.Pull` records nothing in rec (`bolt.go:343-356`), so `hubMovedOrCurrent` (`internal/fabriccore/hubpull.go:188`) reads a moved board as current.

### [MEDIUM] Push retry's replay and realign stay in process inside a tent

**Location:** `internal/fabricengine/pushclassified.go:1017`

**Issue:** The Seen names boltreplay and realign as records-store writes to route.
`retryBoltPush` fetches and then runs `replayBoltOntoUpstream` or `realignOrReplayBoltOntoUpstream` in process.
`boardengine/sync.go`'s `syncBoard` reaches it through `bolt.Push`.
The change description's "Left out" names `Bolt.Push`, but the record carries no ruling that narrows the goal.

### [MEDIUM] No test of the host records pull's refusals or undo

**Location:** `internal/fabricengine/broadhostgitrequest_linux_test.go:414`

**Issue:** The records pull subtest drives only the fast-forward.
The refusal of a move that would overwrite a change, and the move back of the branch when that happens, have no test.
That undo guards against a records branch left ahead of its index and worktree, which is corrupted state.
The focus question asked whether the tests cover the refusals as well as the accepts:
`TestDecide` does for the broker's admission rules, but the host run's own refusals are uncovered.

### [LOW] Every failed worktree move reads as an overwrite

**Location:** `internal/fabricengine/hostrecords.go:125`

**Issue:** The error after a failed `ReadTreeMove` always says the pull would overwrite an uncommitted change and names committing or dropping it as the way forward, whatever the cause.

### [LOW] Blast radius narrower than what the diff can break

**Location:** `_lym/landing/summary.md:106`

**Issue:** The merge-danger prose itself says an older daemon refuses the new operations.
That covers `records-pull` from a tented `PullWeft` too, which is no board write, so `board` names less than the diff can break.

## Rejected

- Lens code-scope's finding 2, that the records side of `Fabric.Pull` is not routed: the Seen's parenthetical names the verbs in scope (`Bolt.Pull`, `PullThenCommitWritten`, `PullWeft`, boltreplay and realign), and `Fabric.Pull` is none of them; the change description gives its reason for leaving it out, a code-store fetch the tent holds no write grant for.

## Focus verdicts

- Locking against the write locks the tented verb holds: not a defect.
  A board commit and a records commit or pull take no board or records write lock on the host, so `CommitWritten`, `CommitPathsHeld`'s lock-holding callers (`boardengine`, `hubevents`, `heddle`) and `boardengine`'s `commitDirty` under `Bolt.Sync`'s push lock cannot wait on themselves.
  A board pull takes the push and write locks on the host, and the tented `Bolt.Pull` and `PullThenCommitWritten` ask for it holding neither.
  The in-process forms of these verbs already take those locks themselves, so no caller can hold them across the call.
  The records pull takes only the remote-refs lock, which `gitrepo.Repo.Pull` takes in process as well.
- Host-side rules: `checkGitRequest` refuses every field a board commit or a pull does not take, a pathspec with a leading colon or outside the checkout, and the request carries no ref, remote or option. The `TestDecide` rows cover the refusals as well as the accepts.
- Seam coverage: every board commit outside `fabricengine` goes through a `Bolt` method that routes, since `BoardDir` and `BoltDir` name the same directory (`fabriclayout/hubpaths.go:33`); the gap is F3.
- creelcli wiring against `request.go`: the operation names, fields and `skip`/`skipDetail` answer fields agree.
- PATTERN and docs: the changed entry and background files match the code, apart from the wording F1 corrects.
- Tests: no assertion was loosened and no added test duplicates another; the gap is F4.
