---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md#D5
    summary: "D5's creelcli flow copies one hub yet promises each step its own daemon, socket and journal directory, which creel's geometry cannot give, and its cross-hub and hubs steps need more hubs than one"
    fix: "In D5's internal/creelcli bullet, replace 'copies one hub and runs its steps in order over it, each step on pair slugs of its own, and each step keeps its own daemon, socket and journal directory, as today' with the hubs the flow copies and which steps share each. Base it on hubgeom.CreelGeometry, internal/hubgeom/creelgeom.go:20-37, which derives SocketPath, JournalDir, LockPath, DaemonLogPath and FlagDir from the hub path alone, so steps on one hub share one daemon, socket and journal. Steps that touch only pair-scoped mail share one hub, run in order, on pair slugs of their own and under one daemon. The cross-hub post and read step and the hubs steps take the second hub that addHub copies today (internal/creelcli/cli_test.go:389-407). A step that plants or breaks hub-level state keeps a hub of its own: the malformed journal line (cli_test.go:704), the daemon log truncation (cli_test.go:1889) and the removed shortname record (cli_test.go:566). Drop the per-step daemon claim and its rationale clause 'the per-step daemon keeps the journal assertions apart'. Update the D5 acceptance criterion's 'single-hub TestCreelCLI with a daemon per step (tier1)' to match. Unverified: which other TestCreelCLI subtests change hub-level state; the plan reads each subtest's setup."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md#D6
    summary: D6's deletion bound and its criterion cover only deleted top-level tests, but most of the cut drops subtests and cases inside top-level tests D5 keeps, so those deletions have no bound
    fix: "In D6's Bound paragraph, D8's map bullet and the D6 acceptance criterion, make the map name each deleted subtest and table case as well as each deleted top-level test, under the family whose row or kept flow now holds its rule. The D6 criterion then reads: every deleted top-level test, subtest and table case appears in D8's map under the family whose row or kept flow now holds its rule. Cases this must reach include TestCLI's steps (internal/boardcli/cli_test.go:109), TestCreelCLI's subtests (internal/creelcli/cli_test.go:471), TestStore_Mail's cases (internal/creelengine/verbs_test.go:146) and the slackengine loop tests' subtests (for example internal/slackengine/relay_test.go:324)."
  - id: F3
    severity: BLOCKING
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md#D7
    summary: D7 gives boardtest a builder cap equal to what the cut leaves, but D5 merges boardtest's only hub test into the engine's sync flow, leaving zero sites, and RequireFixtureBuilderCap fails below one
    fix: "Settle where the merged sync flow lives, in D5's internal/boardengine bullet, and make D7 agree. Either keep the merged sync flow in internal/boardengine/boardtest, so its hubforge.CopyHub site (boardtest/sync_test.go:31) stays and the boardtest cap stands. Or put it in internal/boardengine and drop boardtest from D7's list, its 'boardtest gets its own' sentence and the D7 criterion's count of four caps. scankit.RequireFixtureBuilderCap calls RequireFloor(t, total, 1, ...) at internal/testkit/scankit/buildercalls.go:89, so a directory with no builder call site fails at any cap, and gitkit.HermeticGitEnv in boardtest/testmain_test.go:18 is exempt."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md#D3
    summary: D3 names families to move that are already pure and mostly table-tested, leaving it to Plan to find which families have a move at all
    fix: "Do the check in D3 and record it. Mark as fold, each with its function and its existing test: the writers' retry decision afterOwnerPush (internal/boardengine/ownerplan.go:259) with rows in TestBoardWrite_PullAndPushOutcomes (ownerplan_test.go:420); the registry check and no-op Registry.Check and Registry.apply (registrysetter.go:55, :102) under TestRegistryCheck; the by-entry merge FabricReplay.Apply (replay.go:484) under the tier0 TestFabricReplay (replay_test.go:245); slackengine's loopWait (backoff.go:50-83), operatorMentions.due (knockoffmention.go:61) and ChannelEntry.PruneThreads (channelmap.go:117) with rows in TestChannelMap (channelmap_test.go:138). Name only the rules still inline as moves: WriteHold's standing and repeat judgement (holdwrite.go:66-80), and in sync.go the progress rule committed || len(losses) > 0 (sync.go:131) and settleOwedPush's entry-equality check (sync.go:61-81). The loop-until-clean belongs to fabricengine's Bolt.Sync and is out of scope. Unverified: the remaining D3 families (boardcli runsettings and intake, creelengine tenting, delivery and verb validation, slackengine retry cap, bridge-in drop and relay start) were not each checked for an existing pure function; check them the same way before D3 lists them."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md#D3
    summary: D3's internal/creelcli families, a claim choice and a host-or-in-process choice, do not exist in the files it names
    fix: "Drop D3's internal/creelcli bullet's two families. claimFor (internal/creelcli/cli.go:227-236) only reads the environment, the terminal and the parent process, and has no branch. RunHostMerge, TentHost and askHostGit, and BrokerDial and BrokerClient (hostmerge.go:19-47, hostrecords.go:18-86, brokerdial.go:21-49) always take the broker. The tent-or-in-process choice is shuttleengines.Access and fabricengine.InstallTentHost, both out of scope. State that internal/creelcli has no rule move and its cut is a fold of TestCreelCLI and the deletions D6 allows, as the board entry's 'Discussion may conclude that a package needs no rule move and only a fold' permits. Correct the support log's bound-breaker 5 line to match."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md#D3
    summary: D3 folds the skip bypass's cases into skipenv.go's test, but ApplySkipEnv reads the environment and the tier1 cases pin the writers' skip branches, which that test never reaches
    fix: "Replace D3's sentence 'The skip-git and skip-push bypass is already pure in internal/boardengine/skipenv.go, so its cases fold into that file's test.' with: TestBoardWrites_UnderTheSkipVariables's cases (internal/boardengine/statuspushed_integration_test.go:185-229), an owner written with no commit under BOARD_SKIP_GIT and a status committed with no push under BOARD_SKIP_PUSH, become rows of D5's concurrent-writer flow or its push and replay flow. TestApplySkipEnv stays as the test of the environment fold. ApplySkipEnv reads os.Getenv (skipenv.go:13-20) and is not pure, and the branch those cases pin is the writers' own, as in SetOwners's cfg.SkipGit || cfg.SkipPush test (ownerset.go:179-187) and commitBoardWriteAndPush's (registrysetter.go:173-180)."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md#D4
    summary: "D4 puts every package's flows and rig in its external test package, but all of internal/creelcli's test files are package creelcli, and its smoke support is shared with the out-of-scope tier3 tests"
    fix: "Add to D4: internal/creelcli has no external test package, so its flows and rig stay in its internal test files, package creelcli, and the rig replaces the per-file builders there. Keep smoke_helpers_test.go's helpers that internal/creelcli/smoke_llm_test.go (tier3, out of scope) uses unchanged. Change D5's internal/creelcli bullet and the D4 criterion's 'in its external test package' to name this exception."
  - id: F8
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md#D7
    summary: "D7's bound, that a new hub step still raises the count, fails for internal/boardcli and internal/boardengine, whose git runs largely through calls the scan does not count"
    fix: "Rewrite D7's Bound paragraph to state what the cap counts and what it misses. It counts call sites into internal/hubforge and internal/gitkit alone (internal/testkit/scankit/buildercalls.go:19-22). It does not see boardengine's git through boardkit.InstallReplay and the fabricengine calls NewBolt, PushPairAnchored and ReconcileOrigin, nor boardcli TestCLI's raw git init and its runCLI steps' git (internal/boardcli/cli_test.go:8-12, :47). Name what bounds those paths instead: D8's tier1 git-call figure and the package's cost baseline under PATTERN-test-speed. Unverified: the boardcli line numbers come from the bound-breaker fork's read of cli_test.go."
  - id: F9
    severity: MEDIUM
    class: scope
    origin: handler
    location: _lym/discussion/decision-record.md#Scope
    summary: Moving rules out of internal/creelengine/verbs.go changes the length of a file the file-length ratchet lists, so cmd/lym/filelength_test.go must change, and Scope does not list it
    fix: "Add to Scope In: the ratchet entry of internal/creelengine/verbs.go in cmd/lym/filelength_test.go, lowered to the file's new line count, or removed once the file is at or under the 1000-line cap. The guard fails a listed file that shrinks without its entry lowered and one that grows (fileLengthFailures in cmd/lym/filelength_test.go). Add to Constraints: PATTERN-file-length, a moved rule never grows a ratcheted file, and each such file's entry follows its new count in the same change."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md#D9
    summary: "D9's 'Known holders in scope' leaves out holders the backgrounds name, and calls two intake tests 'the intake test'"
    fix: "In D9's known-holders sentence, name the two intake tests pattern/PATTERN-tent-exits.md names: TestIntakeClose and TestIntakeImport_UnclosedIssueReportsShortResultAndClosePayload in internal/boardcli/intake_test.go. Add TestPeerProcess_OtherNetNamespace in internal/creelengine/peer_netns_linux_test.go, which pattern/PATTERN-agent-addressing.md names. Add TestCreelStore_DeliverySeamImports in internal/creelengine/seam_enforcement_test.go, which pattern/PATTERN-reed-panes.md names. Name TestDaemon_Lifecycle in internal/creelengine/server_test.go, which pattern/PATTERN-strand-broker.md names, in place of 'the daemon tests'."
  - id: F11
    severity: LOW
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md#D3
    summary: D3 moves slackengine and creelengine wait and retry rules without saying where they land, and cmd/lym/daemonwakeups_test.go and PATTERN-daemon-wakeups name the loop files that hold them
    fix: "Add to D3: a moved wait, backoff or retry rule stays in the file cmd/lym/daemonwakeups_test.go's unboundedWaitFiles lists for its loop, such as internal/creelengine/deliver.go, internal/slackengine/relay.go or internal/slackengine/holder.go. A rule moved to a new file adds that file to the list, and pattern/PATTERN-daemon-wakeups.md's line for the loop names it, in the same change."
  - id: F12
    severity: LOW
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md#D8
    summary: "D8 ties a package_costs latest row to this run by its measured time alone, but that row is hub-wide and any slug's run on either machine can set it in the same window"
    fix: "In D8's git-call bullet, add: the row's host is the machine that ran the call, and the figure is read at once after the call. A later measured time than the call's end, or another host, means another run set the row, and the call is run again. Unverified: whether lym gate report --slug narrows package_costs; its help says package_costs is hub-wide."
  - id: F13
    severity: LOW
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md#D1
    summary: "D1 asks for table tests over unexported functions, which the test-economy rule's line 'An unexported helper is tested through the surface that uses it' does not admit, and the record does not say what admits them"
    fix: "Add to D1's rationale the rule that admits its tables. PATTERN-loom-core's Goto guards section keeps a guard in internal/loomcli as a function over injected reads with tier0 rows in that package, and the board entry allows a rule's pure function in its own package with a table test. Bound the exception there: a table covers a decision over read facts, never a helper the exported surface already reaches in a tier0 test."
  - id: F14
    severity: NIT
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md#D2
    summary: "D2 says the exported API does not change, while D6 and the PATTERN-test-only-code constraint delete a production helper only deleted tests used, which may be exported"
    fix: "In D2, change 'and the package's exported API does not change' to 'and the package's exported API does not change, bar an exported helper only deleted tests used, which PATTERN-test-only-code removes'."
  - id: F15
    severity: NIT
    class: consistency
    origin: handler
    location: _lym/discussion/support-log.md#Interview
    summary: The support log's interview puts Turn 3 before Turn 2, and its question ledger puts Q12 between Q8 and Q9
    fix: "In _lym/discussion/support-log.md, move the 'Turn 2 — design batch, settled by auto-pick' section above 'Turn 3 — lens review', and move the Q12 ledger line after Q11."
---

### [BLOCKING] D5's creelcli flow cannot keep a daemon, socket and journal per step on one hub

**Location:** `_lym/discussion/decision-record.md`, D5, the `internal/creelcli` bullet.

**Issue:** `hubgeom.CreelGeometry` (`internal/hubgeom/creelgeom.go:20-37`) derives the socket, journal, lock, daemon log and flag directory from the hub path alone.
`hubClient` (`internal/creelcli/cli.go:205-222`) dials that socket, so every step on one hub shares one daemon and one journal.
Today each subtest is kept apart by its own `hubforge.CopyHub` in `newRig`.
D5's promise of a daemon, socket and journal per step needs a new production seam, and D2 rules that out.
The kept cross-hub and `hubs` steps also need further hubs, which `addHub` copies today.
Steps that plant a malformed journal line or truncate the daemon log would leak into every later step.
This answers the focus's third question: on one hub, the daemon, socket and journal are the shared state.
Three lenses raised this, and I merged them here.

### [BLOCKING] D6's deletion bound misses subtests and cases

**Location:** `_lym/discussion/decision-record.md`, D6 Bound, D8 map, D6 criterion.

**Issue:** Most of this cut removes subtests and cases inside top-level tests that D5 keeps: `TestCLI`, `TestCreelCLI`, `TestStore_Mail` and the slackengine loop tests.
The map names only absorbed top-level tests, and the criterion checks only deleted top-level tests.
A dropped subtest never shows in the map, so "a rule the map does not name keeps its test" bounds none of those deletions.
The rubric asks every guard removal to state a bound, and this one does not reach most of what is removed.

### [BLOCKING] The boardtest cap cannot pass once D5 merges its sync test

**Location:** `_lym/discussion/decision-record.md`, D7, with D5.

**Issue:** `boardtest`'s one builder call site is `hubforge.CopyHub` in `sync_test.go:31`.
D5 merges that test into the engine's sync flow, and `RequireFixtureBuilderCap` refuses a directory with no builder call (`buildercalls.go:89`).
D7's criterion, a cap equal to the count the change leaves, is then 0 and cannot pass.
Two lenses raised it as BLOCKING; the plan would write a test that fails on the tip.

### [MEDIUM] D3 lists families that are already pure

**Location:** `_lym/discussion/decision-record.md`, D3.

**Issue:** Several named families already have a pure function, and most have tier0 rows:
the writers' retry decision, the registry check and no-op, the replay merge, the slack loop wait, the mention-due rule and thread pruning.
D3 hands Plan the job of finding which families are already pure, which is a deferred fact the design rests on.
This affects the focus's first question.
I filed it once, as a finding about the method, per the rubric's rule for recurring enumeration gaps.

### [MEDIUM] D3's creelcli families do not exist

**Location:** `_lym/discussion/decision-record.md`, D3, the `internal/creelcli` bullet.

**Issue:** `claimFor` has no branch, and the host routes and broker dial always take the broker.
The tent-or-in-process choice lives in `shuttleengines.Access` and `fabricengine.InstallTentHost`, outside scope.
The support log's resolution of the earlier bound-breaker 5 point rests on this false premise.

### [MEDIUM] The skip bypass fold drops the writers' skip branches

**Location:** `_lym/discussion/decision-record.md`, D3, the `skipenv.go` sentence.

**Issue:** `ApplySkipEnv` reads `os.Getenv`, so it is not pure.
`TestApplySkipEnv` checks only the environment fold, while the tier1 cases pin `SetOwners`'s and `SetStatusPushed`'s skip branches.
D6 would delete those cases under a holder that does not hold their rule.

### [MEDIUM] D4's external test package does not exist for creelcli

**Location:** `_lym/discussion/decision-record.md`, D4.

**Issue:** All 17 `internal/creelcli` test files are `package creelcli`.
Moving the flows out forces a new external package and export members, and it touches support shared with the tier3 smoke tests the run cannot re-prove.

### [MEDIUM] D7's bound does not hold for boardengine and boardcli

**Location:** `_lym/discussion/decision-record.md`, D7 Bound.

**Issue:** The scan counts calls into `hubforge` and `gitkit` alone.
boardengine's tests drive git through `boardkit` and `fabricengine` calls too, and boardcli's `TestCLI` runs raw git per step, so a new git step there raises no count.
I merged the existing-paths and bound-breaker reports here.

### [MEDIUM] The file-length ratchet is outside the declared scope

**Location:** `_lym/discussion/decision-record.md`, Scope.

**Issue:** `cmd/lym/filelength_test.go` lists `internal/creelengine/verbs.go` at 1397 lines.
It fails both when the file shrinks without its entry being lowered and when it grows.
Moving the verb-body validation out of `verbs.go` forces an edit there, and Scope's In list does not name it.
The guard runs in `darn-guards` and `finalize`, so the gap shows only late.

### [LOW] D9's known-holders list is incomplete

**Location:** `_lym/discussion/decision-record.md`, D9.

**Issue:** D9's general rule covers every named holder, but its list leaves some out:
the second intake holder, `TestPeerProcess_OtherNetNamespace` and `TestCreelStore_DeliverySeamImports`.
The plan writer reads the list as the set to protect.

### [LOW] Moved wait rules can leave the daemon-wakeups scan

**Location:** `_lym/discussion/decision-record.md`, D3.

**Issue:** The sub-second scan reads only the files `unboundedWaitFiles` lists, and the background names those files.
D3 does not say where moved wait and retry rules land.

### [LOW] D8's measured-time tie does not single out this run

**Location:** `_lym/discussion/decision-record.md`, D8.

**Issue:** `package_costs` `latest` is hub-wide and written by any host.
Another run of the same package in the window passes D8's check.
Cached results are already dropped from costs, so the cache case holds.

### [LOW] D1's internal tables need the rule that admits them

**Location:** `_lym/discussion/decision-record.md`, D1.

**Issue:** The test-economy fragment says an unexported helper is tested through the surface that uses it.
D1 asks for tables over unexported functions and does not cite the precedent that admits them, PATTERN-loom-core's goto guards, nor bound it.

### [NIT] D2's exported-API promise against test-only helper deletion

**Location:** `_lym/discussion/decision-record.md`, D2.

**Issue:** D6 and the PATTERN-test-only-code constraint can remove an exported helper, which D2's wording forbids.

### [NIT] Support log turns and ledger out of order

**Location:** `_lym/discussion/support-log.md`, Interview and Question ledger.

**Issue:** Turn 3 comes before Turn 2, and Q12 sits between Q8 and Q9.

## Rejected

- Bound-breaker's claim that D9's rule leaves `PATTERN-agent-addressing`'s generic line, held by the tests in `internal/creelengine`, `internal/creelcli` and `internal/slackengine`, open to falsification: the line names packages, not tests, and D5 keeps flows in each of them, so a cut cannot make it name a test that is gone.
- Existing-paths' D8 trace, which reports a passing path: it is no finding, and bound-breaker's narrower point is kept as F12.
- The D5 creelengine and slackengine flows: the walkthrough and interactions lenses held them, and slackengine is already one top-level test per loop, so D5 there only shapes the subtest cut that F2 bounds.
