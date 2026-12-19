```yaml
lens: bound-breaker
outcome: reported
```

Lens: bound-breaker. I attacked every bound, guarantee and claim about existing code in the record.

**Claims attacked**
- D5 creelcli: one shared hub, with each step keeping its own daemon, socket and journal directory "as today". **Broken.**
- D7 `boardtest` cap at "the count the cut leaves", together with D5 merging `boardtest`'s `TestSync`. **Broken.**
- D7 bound: a new hub step still raises the count, for `internal/boardcli`. **Broken.**
- D7: the check scans one directory, so `boardtest` needs its own cap. Held (`Shallow: true`, buildercalls.go:79).
- D3 boardengine: the owner, hold and registry writers' retry and no-op decision is a family to move. **Broken:** it is mostly pure and table-tested already.
- D3 slackengine: backoff, mention-due and thread-cursor pruning are decided inside loops. **Broken:** already pure.
- D3 creelcli: a claim choice and a host-or-in-process choice exist in the named files. **Broken.**
- D3: the skip-git and skip-push bypass is already pure, so its cases fold into skipenv's test. **Broken.**
- D9: the known in-scope holders list is complete. **Broken.**
- D8: a `measured` time inside the run shows the run reached the package and was not cached. Held for the cache case: cached output is dropped from costs (gatecli/counters.go:624). Partly broken by other writers of the hub-wide row.
- D4: `internal/creelengine` flows go in the external test package. Held: tenting, server, verbs, deliver and crosshub tests are already `package creelengine_test`.
- D7 rejected alternative: `internal/creelengine` and `internal/slackengine` build no hub. Held (tier1 `git_calls` 0 in `lym gate report`).

**Findings**

1. BLOCKING · design · D5 `internal/creelcli` bullet — the shared hub cannot give each step its own daemon, socket and journal directory.
   - `hubgeom.CreelGeometry` derives `JournalDir`, `DaemonLogPath` and `SocketPath` from the hub path alone (internal/hubgeom/creelgeom.go:26-34).
   - Every CLI verb dials the socket it computes from `location.HubPath` (`hubClient`, internal/creelcli/cli.go:205-222). So a step cannot be given a socket of its own unless the verb under test fails to find it.
   - Today the separation comes from one `hubforge.CopyHub` per subtest (`newRig`, internal/creelcli/cli_test.go:361-376).
   - Counterexample: the step at cli_test.go:704 plants a malformed journal line. On one hub, it lands in the journal directory every later step's daemon reads at start.
   - The daemon-log truncation step (cli_test.go:1889) likewise writes the shared `daemon.log`.

2. MEDIUM · design · D7 together with D5 `internal/boardengine` — the `boardtest` cap cannot pass after the sync merge.
   - `boardtest`'s only builder call site is `hubforge.CopyHub` in `TestSync` (internal/boardengine/boardtest/sync_test.go:31). D5 merges that test into the engine's sync flow.
   - After the merge, `RequireFixtureBuilderCap` fails its own floor of at least one builder call (internal/testkit/scankit/buildercalls.go:89). A cap equal to the count the cut leaves would be 0, which can never pass.
   - The record never says which package the merged flow lives in.

3. MEDIUM · design · D7 bound for `internal/boardcli` — the cap is blind to where boardcli's git cost comes from.
   - `TestCLI` seeds its repository with a raw `git init`, and each `runCLI` step spawns `git rev-parse` (internal/boardcli/cli_test.go:8-12, 47).
   - The scan counts only calls into `hubforge` and `gitkit` (buildercalls.go:19-22).
   - So a new `TestCLI` step adds git calls without raising the counted sites. The cap only covers the five sites in the three integration tests D5 keeps anyway.

4. MEDIUM · design · D3 `internal/boardengine` and `internal/slackengine` bullets — families named for a move are already pure, and most are already table-tested.
   - The writers' shared retry decision is `afterOwnerPush` (internal/boardengine/ownerplan.go:259), with rows in `TestBoardWrite_PullAndPushOutcomes` (ownerplan_test.go:420, 506).
   - The registry's check and no-op are pure `Registry.Check` and `Registry.apply` (registrysetter.go:55, 102), held by `TestRegistryCheck`.
   - Only `WriteHold`'s inline standing and repeat judgement is still inside a closure (holdwrite.go:66-80).
   - In slackengine:
     - `loopWait` is pure (backoff.go:50-83).
     - `operatorMentions.due` is pure (knockoffmention.go:61).
     - `ChannelEntry.PruneThreads` is pure and has rows (channelmap.go:117; channelmap_test.go:138).
   - The record calls these the places where a test drives a whole loop to prove one decision. That premise is unchecked, so the plan would size moves that do not exist.

5. MEDIUM · design · D3 `internal/creelcli` bullet — the two families named do not exist in the named files.
   - `claimFor` (cli.go:227-235) has no branch; it only reads the environment, the terminal and the parent process.
   - `RunHostMerge`, `CommitRecordsOnHost` and the other host routes, and `BrokerDial`/`BrokerClient` (hostmerge.go:19-47, hostrecords.go:18-86, brokerdial.go:21-49) always take the broker. None makes a host-or-in-process choice.
   - That choice lives in `shuttleengines.Access` (pattern/PATTERN-strand-broker.md:15-21) and `fabricengine.InstallTentHost` (PATTERN-tent-git-writes.md:333), both out of scope.
   - So creelcli has no rule to move, and its cut rests on the fold alone.

6. MEDIUM · design · D3 `skipenv.go` sentence — the bypass is not pure, and folding drops what the tier1 cases pin.
   - `ApplySkipEnv` reads `os.Getenv` (internal/boardengine/skipenv.go:13-20).
   - The tier1 cases `SkipGitWritesTheOwnerWithNoCommit` and `SkipPushCommitsTheStatusOnly` (statuspushed_integration_test.go:185-211) pin the writers' skip branches (sync.go:108-111; ownerset.go:182-186; registrysetter.go:178-180), not the fold.
   - Folding them into `TestApplySkipEnv` leaves those writer behaviours with no row or flow.

7. MEDIUM · consistency · D9 "Known holders in scope" — the list misses holders the backgrounds name.
   - pattern/PATTERN-agent-addressing.md:520-521 names `TestPeerProcess_OtherNetNamespace` in `internal/creelengine/peer_netns_linux_test.go`.
   - pattern/PATTERN-tent-exits.md:466 names two intake tests, `TestIntakeClose` and `TestIntakeImport_UnclosedIssueReportsShortResultAndClosePayload`, where D9 says "the intake test".
   - PATTERN-agent-addressing.md:498 also holds its across-machines rule by "the tests in" `internal/creelengine`, `internal/creelcli` and `internal/slackengine`. A cut can falsify that line, and D9 is silent on it.

8. LOW · design · D8 `measured` tie — the time window does not single out this run's figures.
   - `package_costs` `latest` is hub-wide and is written by any slug's run on any host (`lym gate report` rows show `neve` and `septim` side by side).
   - Counterexample: another task's gate run of the same package on either machine, inside this run's window, sets a `latest` whose `measured` time passes D8's check but comes from another tree.
   - D8 names neither the `host` field nor any check of the slug.

**Tool calls**
1. Grep of the creelcli rig and `creelengine` test package names — to learn how each subtest gets its hub and socket; the manifest lacked the rig body.
2. Read of `newRig`, `addHub` and `startDaemon` in creelcli/cli_test.go, plus the `package` line of each `creelengine` test file — to confirm where per-step geometry comes from.
3. Grep of `hubgeom.CreelGeometry` — one hop past the rig, to see whether socket and journal paths derive from the hub path.
4. Grep of gatecli for cached-result handling — to test whether a cached run could fake D8's `measured` time.
5. Grep of builder sites in `boardtest` and boardcli, plus `boardkit.InstallReplay` — to count what each D7 cap would scan.
6. Grep of boardkit exports and how boardcli `TestCLI` seeds its repository — to check whether the boardcli cap sees TestCLI's git.

I created no throwaway repository.
