---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/fabricengine/runners.go#runEnv
    summary: Registry runners take verb state from runEnv (env.anchor's look errors, env.push's branch and retry, env.pushSide) instead of action fields, against D3 and PATTERN-fabric-core, with no recorded departure
    fix: "Move each verb-specific input off runEnv onto the action the core emits. (1) The ref delete and push that pushside.go emits with no Ref get the side's branch set as Ref by the core, and runPush/runRefDelete drop their env.push branch. (2) SeamRejectionRetry and the pair push's records push (env.pushSide) become seam actions whose runner input is a field of the action, or the core ends the list at them so the engine runs them outside the registry. (3) runLymDirMove (anchorchange.go:596) stops reading c.facts.LymErr and c.facts.NewLymErr; the anchor-change rule in fabriccore checks those snapshot facts and ends the list before it emits the move. Handles and shared plumbing (reader, rec, tokens, fabric, sleep, notifier) may stay on runEnv, since G7 hands runners the reader's handles. Then correct the fabricengine doc.go hunk that says some verbs' runners act on a handle the env carries, so it names only handles. Unverified: whether fabriccore's push-side and anchor-change snapshots already carry the branch name and the look errors; if one does not, add it to the snapshot the engine reads."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-scope
    location: internal/gitrepo/refcreate.go:21
    summary: gitrepo gains UpdateRef, an unconditional overwrite of any ref including refs/heads/*, against D4's no-destructive-method rule and the summary's claim, and outside the destructive guard's view
    fix: "Delete UpdateRef from internal/gitrepo/refcreate.go and its entry from gitrepoPinnedRunBoundMethods in cmd/lym/gitrepoboundary_test.go:132. Write the held-records ref in internal/fabricengine/destroy.go with a helper beside deleteLocalRef (destroy.go:1635), which runs update-ref there as deleteLocalRef runs its delete, and call it from KeepHeldRecords (landing.go:233). Keep the overwrite semantics: the base write at landing.go also overwrote, and a create-only write would refuse a run whose held ref already stands."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/fabricengine/pull.go:734
    summary: weftEndedByOrigin hands gitrepo.New as an opener to weftEndedCandidates, so the Bolt checkout's handle is opened outside the reader, against D4/G6; the summary's one-caller claim misses it
    fix: "Give weftEndedByOrigin a reader parameter (reader *snapshotReader) and pass reader.repo in place of gitrepo.New at pull.go:734. Thread a reader from each caller: pushclassified.go:1060, which also builds a bare &Fabric{records: repo}, and every other caller a grep for weftEndedByOrigin( finds. Then the only reference to gitrepo.New in the engine is snapshotread.go:105."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: cmd/lym/remoterefslock_test.go#TestRemoteRefsLock_FabricengineFetchesWritingTrackingRefsGoThroughGitrepo
    summary: FetchUnderHeldRemoteRefs runs fetch with no lock, and the remote-refs lock guard only scans []string literals holding fetch, so a new engine fetch through it that writes tracking refs passes unseen; the recordsprobe.go entry was dropped instead of the scan being widened
    fix: "In the guard's ast.Inspect, also flag every call expression whose selector is FetchUnderHeldRemoteRefs in internal/fabricengine, unless the file:function is on remoteRefsLockFetchAllowlist. Add allowlist entries, each with its reason: recordsprobe.go:fetchWeftBranchTip (probe clone), remoteleftover.go:probeWeftLeftover and remoteleftover.go:probeLiveLocalWeft (--refmap= FETCH_HEAD only), originreconcile.go:fetchMovedHeads (already listed). Unverified: the function names at remoteleftover.go:156 and recordsprobe.go:201 beyond those read; confirm them before writing the keys."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/fabricengine/broadguards_test.go#TestDestructionGate_RefusesOrActsPerCheck
    summary: The tracked-on dirtiness check, rebuilt on typed Status entries, has no test that drives a dirty tracked path the act rewrites and asserts the refusal with the work kept
    fix: "Add a row to TestDestructionGate_RefusesOrActsPerCheck beside the tracked-except row (broadguards_test.go:94): leave an uncommitted change on a tracked path a tracked-on act rewrites (ResetParentToOrigin or DropLocal), run the act, and assert the CheckDirtiness refusal and that the change is still on disk. Unverified: that the table's setup can build a tracked-on act, and that the row fails once checkTrackedPathDirtiness is broken."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/fabricengine/runners.go#runTag
    summary: The set-aside tag that keeps an ended run's commits reachable before a replay's reset now runs through the registry's local ActionTag with the hub resolved in the runner, and no engine test asserts the tag exists afterwards
    fix: "Add one engine row to an existing broad pull test (broadsync_test.go) where a records or Bolt replay meets a local commit of a run origin has ended, and assert the set-aside tag exists and points at that commit after the pull. Unverified: that the broad pull fixtures can mark a run ended on origin's Bolt checkout, and that the row fails once runTag's Local branch is broken."
  - id: F7
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/fabricengine/forkrecords.go:163
    summary: Helpers a rule run reaches still build their own newSnapshotReader per call, so one run can open a repository more than once, short of G7
    fix: "Pass the run's reader into PathTracked's internal path (forkrecords.go:163), CommitRecordsPaths, ExcludeAnchoredDir (gitexclude.go:221), HoldRecordsWriteLock, CommitShortname (recordsgit.go:532) and the Open(pair) in pullPairSide (hubpull.go:774), keeping each exported entry's own reader for outside callers."
---

### [BLOCKING] Runners read verb state from runEnv

**Location:** `internal/fabricengine/runners.go:139` (`runEnv`), `internal/fabricengine/anchorchange.go:596` (`runLymDirMove`)

**Issue:** D3 says an action carries every input its runner needs, a runner reads no verb's steps struct, and a difference between two verbs' runners of one kind is a field of the action.
`runEnv` now carries `anchor`, `push` and `pushSide`, and runners branch on them:
a ref delete or push with no `Ref` acts on `env.push`'s branch, the rejection retry seam is `env.push`'s retry, and `runLymDirMove` returns `c.facts.LymErr` from the anchor change's own facts.
These are the steps structs under another name.
`doc.go` was rewritten to permit this, `PATTERN-fabric-core` was not, and no commit carries a `Pattern-Departure:` trailer.
Kept at the lens's severity because it departs from a decision the record states outright.

### [MEDIUM] gitrepo gains an unconditional ref overwrite

**Location:** `internal/gitrepo/refcreate.go:21`

**Issue:** `UpdateRef` runs `update-ref <ref> <target>` with no old value and no namespace check, so it can move any branch.
D4 and the summary say gitrepo gains no destructive method, and the destructive guard scans only `internal/fabricengine`, so it cannot see the method.
Its one caller is the held-records ref in `KeepHeldRecords`.
Raised by lenses code-scope and code-affected-set.

### [MEDIUM] gitrepo.New is still opened outside the reader

**Location:** `internal/fabricengine/pull.go:734`

**Issue:** `weftEndedByOrigin` passes `gitrepo.New` as a function value, so `weftEndedCandidates` opens the Bolt checkout outside the reader.
A grep for the call form finds only `snapshotread.go:105`, which is how the summary's claim passed.

### [MEDIUM] The lock-free fetch escapes the remote-refs lock guard

**Location:** `cmd/lym/remoterefslock_test.go`, `internal/gitrepo/remoterefslock.go:94`

**Issue:** Every engine fetch now goes through `FetchUnderHeldRemoteRefs`, which takes no lock.
The guard only sees `[]string` literals holding `"fetch"`, so the guard now passes on any future unlocked tracking-ref fetch.
Today's callers are all legitimate.
The method also serves FETCH_HEAD-only fetches that hold no lock at all, which its name does not describe (lens code-correctness).

### [MEDIUM] Tracked-on dirtiness has no refusal test

**Location:** `internal/fabricengine/broadguards_test.go`

**Issue:** The check that stops a replay pick, `DropLocal` or `ResetParentToOrigin` from writing over uncommitted tracked work moved from porcelain parsing to typed status entries.
Only the tracked-except kind has a row, so a break in the rebuilt parse loses work unseen.

### [MEDIUM] The set-aside tag has no engine test

**Location:** `internal/fabricengine/runners.go` (`runTag`, `replayBoardCheckout`)

**Issue:** The local tag that keeps an ended run's commits reachable across the replay's reset was rewritten onto the registry, with the hub now resolved in the runner.
Only core action-list rows pin it.
A break leaves commits unreachable, which is the data-loss case that justifies an engine row.

### [LOW] Per-call readers inside a run

**Location:** `internal/fabricengine/forkrecords.go:163` and the sites in the fix

**Issue:** G7 says a run opens each repository once per process; these helpers open their own reader each call.
The summary admits the gap.

## Rejected

- lens:code-correctness F1 (`WriteTree(nil)` cannot write an empty tree): no caller passes zero entries, and the method is internal to callers this repository controls.
- lens:code-tests F2 (no engine test of the dirty-path read under the replay's locks): the read only feeds the stop's path list, not data safety, so an expensive engine row is not warranted; the core rows pin the verdict.
- handler candidate, Bolt pull fast-forward now records `KindRepoAdvanced`: the base runner at `bolt.go:485` appended the same entry.
- handler candidate, `runRecordsReplay` resolves the hub unconditionally: the base pull replay already called `hubLocation` (base `pull.go:515`).
- handler candidate, the hand-over's prime-records archive error is now always wrapped: `%w` keeps every sentinel and type D8 protects; only the message text changed.
- handler candidate, destroy.go's new helpers run ungated: each replaces a gitexec call that ran ungated in another engine file at the base, so destroy.go gained no new reach.

## Focus departures

- The focus entries as a whole, read over the full diff: the handler read diff pieces 001–006, 010–013, 017, 018, 021 and 024 in full, but not 007–009, 014–016, 019, 020, 022 or 023.
  The four lenses covered the whole diff, and the handler checked each finding that falls in the unread pieces against the landed code.
