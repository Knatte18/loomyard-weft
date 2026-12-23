---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: lymnet/farmlisten/socket.go#serveClient
    summary: "The farm listener now serves a lease or a repin whose peer it cannot read, where it refused both before, so a call outside a tent no longer keeps its behaviour."
    fix: "In lymnet/farmlisten/socket.go add a field `unreadable error` to socketPeer, documented as why the peer could not be read, nil when it was. In serveClient's readPeer error branch keep the warning and set `peer.unreadable = err` before the `defer peer.close()`. In exitedPeerRefusal, before the call of peer.gone(), return the same refusal its poll error gives (`the listener cannot tell whether the gate call's process still runs: <err>; way forward: re-run the gate call`) when peer.unreadable is set. serveClient's lease path and answerRepin in repin.go both call exitedPeerRefusal, so both refuse again; a kernel without SO_PEERPIDFD returns no error from readPeer and is still served, as is every platform but Linux. In lymnet/farmlisten/doc.go, section Gate calls, and in the first bullet of `## Gate calls on the listener's socket` in pattern/PATTERN-gate-farm.md, say that a caller that cannot be read is refused too. In _lym/landing/summary.md replace the two sentences `It still refuses a caller whose process has exited.` and `When it cannot read the caller at all, it logs a warning and goes on, where it used to refuse.` with one that says it still refuses a caller whose process has exited or that it cannot read. No test seam makes the socket option fail, so add no test."
  - id: F2
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#to-check-by-hand
    summary: "The change description says no tests were run, but the task's gate ran the tiers, and it does not name five of the six changed tests that the gate left out."
    fix: "In _lym/landing/summary.md, section `## To check by hand`, replace the line `No tests were run on this change: it was built and vetted, with the integration files too.` with an account of what the verify gate did and did not run. Say that the gate's tier run passed, and that it left out these changed tests, each with its call. In cmd/lym: TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor and TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet, run by `lym gate test --tier 0 ./cmd/lym -- -run '^(TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor|TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet)$'`. In internal/gatecli: TestFarmLeaseFlowsOnOneLiveFarm, TestFarmListenerLifeCycle, TestFarmWorktreeFlowsOnOneLiveFarm and TestPeerLinkFlows, run by `lym gate test --tier 1 ./internal/gatecli -- -run '^(TestFarmLeaseFlowsOnOneLiveFarm|TestFarmListenerLifeCycle|TestFarmWorktreeFlowsOnOneLiveFarm|TestPeerLinkFlows)$'`. Both calls passed on the reviewed tree. Keep the two bullets on pane lines and on the hold in TestPeerLinkFlows."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/reedengine/doc.go:108
    summary: "The package doc still describes ServerPanes.Bindings, which this diff removes."
    fix: "Delete the line `// ServerPanes.Bindings lists the live panes of a server listing with their pids, which place a caller by its pane.` from internal/reedengine/doc.go. The empty comment line after it stays."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/configengine/layers.go#CategoryConfinement
    summary: "The Confinement config category now classifies no live key, yet configengine keeps its branches and tests, and PATTERN-config-layers describes lym confining programs."
    fix: "Remove the category. In internal/creelconfig/config.go map the retired key tented_slack_daily_bytes to configengine.CategoryGuard; a retired key's category only decides that the local and machine layers refuse it, which Guard does too. In internal/configengine/layers.go delete the CategoryConfinement constant with its comment, the `if category == CategoryConfinement` branch in the local-layer check, and the third operand in closedToWorktree, and reword the comments of Category and ValidateWorktree that name confinement. Keep defaultLayerWayForward, which ValidateWorktree uses. In internal/configengine/doc.go drop CategoryConfinement from the ValidateWorktree sentence and delete the sentence `A [CategoryConfinement] key is therefore set only in the hub's default layer.` In internal/configengine/layers_test.go delete the assignment of CategoryConfinement to confined.Categories, the two rows `local refuses a confinement key naming the default-layer set` and `worktree refuses a confinement key naming the default-layer set` and the then unused defaultSet constant, reword the test comment that names a confinement key, and add the substring `lym config mod --layer default --set run=<value>` to wantMore of the row `worktree refuses an executable key`, so the default-layer way forward stays pinned. In pattern/PATTERN-config-layers.md delete the Confinement bullet with its second line, and change `Executable, Sourced file and Confinement also close` to `Executable and Sourced file also close`. Unverified: that the moved assertion fails when the way forward is dropped; break it once to see."
  - id: F5
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/proc/processscope.go:21
    summary: "Comments in proc and claudeengine still explain behaviour by a freezing confinement and by confined Claude sessions, neither of which lym starts any more."
    fix: "In internal/proc/processscope.go delete the line `// A confinement that freezes and kills what it starts needs such a child cgroup.` In internal/shuttleengine/claudeengine/doc.go, sections on resume and the session prober, reword `A leftover entry of a confined session that ended`, `From inside a confinement, a live session registered elsewhere so reads as held by no process.` and `A confined session read from outside its confinement so keeps the state its turns give.` to speak of a session in another PID namespace. In internal/shuttleengine/claudeengine/resume.go, comment of liveHolder, change `for a confined session` to `for a session in another PID namespace`. Change no code: the PID namespace lookup and the scope's delegation stay, since whether anything outside lym still needs them is unverified."
---

### [MEDIUM] The farm listener serves a caller it cannot read

**Location:** `lymnet/farmlisten/socket.go`, `serveClient` and `exitedPeerRefusal`; `lymnet/farmlisten/repin.go`, `answerRepin`

**Issue:** At the review base, a `readPeer` error set `peer.tented = true`, and both the lease and the repin were then refused.
At HEAD the error is only logged.
The empty `socketPeer` has no pidfd and is not marked reaped, so `gone()` answers false and `exitedPeerRefusal` returns no refusal.
A caller outside a tent meets this when `SO_PEERPIDFD` fails with anything but the three errors `readPeer` handles, such as a full descriptor table.
The check that the caller's process still runs is then skipped, although the doc comment of `exitedPeerRefusal` says it refuses a peer that "cannot be told to run".
The board entry says "Each command keeps its behaviour outside a tent."
The change description names the change as a decision, but nothing in the entry asks for it, and creel's `resolve` still refuses on the same error.
The code-correctness and code-scope lenses both raised this.

### [LOW] The change description's account of the test runs is wrong

**Location:** `_lym/landing/summary.md`, `## To check by hand`

**Issue:** The description says "No tests were run on this change".
`lym gate report` shows this task's `darn-write` call with 42910 tests passed and none failed, and its `darn-guards` call with 114 passed.
The rubric's list of changed tests left unrun names six tests, and the description names only `TestPeerLinkFlows` among them.
I ran both calls on the reviewed tree: 18 tests passed in `cmd/lym` and 35 in `internal/gatecli`, with no failure and no skip.

### [LOW] The reedengine package doc names a removed method

**Location:** `internal/reedengine/doc.go:108`

**Issue:** The diff removes `ServerPanes.Bindings` and its subtest, and a search of the Go files finds the name on `ServerPanes` only in this doc line.

### [LOW] The Confinement category has no live key

**Location:** `internal/configengine/layers.go`, `CategoryConfinement`; `pattern/PATTERN-config-layers.md`

**Issue:** The only production use outside `internal/configengine` is the retired `creel.tented_slack_daily_bytes`.
The branch of the local-layer check and the third operand of `closedToWorktree` act on live keys alone, and no module classifies one so.
The pattern still says such a key "decides whether lym confines the programs it starts, or bounds what a confined one may send out", which lym no longer does.
The board entry asks for passages on tents to go, and names only the refusal of executable and sourced-file keys as the worktree rule to keep.

### [NIT] Comments still explain code by confinement that lym no longer starts

**Location:** `internal/proc/processscope.go:21`; `internal/shuttleengine/claudeengine/doc.go`; `internal/shuttleengine/claudeengine/resume.go`, `liveHolder`

**Issue:** "A confinement that freezes and kills what it starts needs such a child cgroup" describes what tenter did.
The claudeengine passages speak of confined Claude sessions, which lym no longer starts.
The code they describe acts on any session registered in another PID namespace, so the comments can say that.

## Focus questions

1. **gitexec:** a local or remote git call takes the same arguments, environment, deadline and errors as the base's path with no freeze.
   `confinedArgs` still builds every call's overrides, and `confine_unix_test.go` and `confine_test.go` are kept.
2. **Kept protections:** no removed code or test carried one.
   The worktree refusal of executable and sourced-file keys, `internal/gocmdenv` and the VS Code trust tests are in place.
3. **farmlisten and creelengine:** F1 is the one changed refusal.
   creel's identity checks and its exited-peer test `TestDaemon_PeerGone` stand.
   The listener's refusal of an exited caller had no test at the base and has none now, as `PATTERN-gate-farm` says.
4. **githubclient, gitrepo, fabricengine, claudeengine:** the branch kept is the one taken outside a tent, and I found no leftover parameter or seam.
5. **Tests:** the socket rows that hold without a tent moved to `TestSocketMessages`.
   The other deleted cases I read covered tent behaviour alone, or a post by an ordinary strand or program that `server_test.go` still drives.
6. **Retired keys:** both load, and `TestLoadConfig` in creelconfig and `TestLoadConfig_RetiredTentingKeyLoads` in shuttleengine pin it.
7. **Docs and rules:** F3, F4 and F5 are the leftovers found.
   The rewritten patterns kept their rules that hold without tenting.

## Rejected

- Resuming a strand whose stored pane line opens with `lym tenter run` fails (code-correctness): the entry asks for every importer of `internal/tenting` to lose its tent code with nothing built in its place, and the change description states the limit.
- The skip matcher keeps `Landlock` and `user bus` (code-scope, code-affected-set): both lenses found no test outside the tent code printing them at the base either, the change description does not claim they went, and the matcher also reads the output of other repositories' tests.
