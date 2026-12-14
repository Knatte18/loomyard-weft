```yaml
lens: coverage
outcome: reported
```

Coverage lens: does every decision and acceptance criterion have a card, and a test that would fail if it broke?

**Findings**

1. **MEDIUM**: acceptance criterion 4 / D7 (a live listener on the old binary with no active run is replaced). The replacement itself is reached by no test.
   - Card 12's `TestStartListeners` drives `startListeners` with a fake `start`. "Reported as replaced" therefore checks only how the deploy prints what the fake returns.
   - Card 10's `TestReplaceListener` covers only the pure decision `farmcore.ReplaceListener`.
   - `gatecli#replaceFarmListener` maps that decision to `runproc.EndRole` plus `startFarmListener`, or to "leave". No planned test reaches that mapping.
   - Mapping "leave", the active-run case, to an end would cut a running gate run. That makes it a critical branch.
   - The criterion asks for a `tools/deploy` test that holds the replacement. As planned, that test passes whatever `replaceFarmListener` does.
   - Evidence: card 10 Intent (`replaceFarmListener` "acts on the decision"); card 12 `TestStartListeners` ("with a fake `start`").

2. **MEDIUM**: Review criterion "the statically linked production `lym` runs `lym quarry toc` … inside a container of an older distribution's userland … the change description names the command, the image and the output" (D2). No card carries it.
   - Card 11 defers it: "Whether the static binary parses on an older userland is the Review criterion's container check and the install probe's to guard."
   - No card plans the container run or writes the change description. D2 also records that Neve has no container tool, so no card says where the check is run.
   - Evidence: card 11's final Intent paragraph.

3. **LOW**: D1, the serial floor read from Hello serials. The plan reads a wider set of hubs than the record names.
   - The record says "the deploy reads the record of each hub on this machine whose farm is on".
   - Card 12's `readHubFarms` lists every live hub, and the serial floor takes "the highest serial any hub's recorded farm names", with no farm-on check and no liveness check.
   - A farm-off hub's stale record can raise the floor. The effect is harmless, since it only raises the serial, but it reads a different operand than the record.
   - The refusal path does check liveness ("listener holds its lock with a connected farm"), so the two halves of the card disagree on which records count.
   - Evidence: card 12 Intent, the `readHubFarms` and `signRelease` bullets.

4. **LOW**: D6, "A dev-stamped listener neither installs nor pushes". No card carries the "nor pushes" half, and the plan does not say it is farm-release-swap's.
   - Card 9 keeps the update path unchanged ("the listener still sends its `lymfarm` until farm-release-swap lands"), so a dev-stamped listener still pushes its `lymfarm`.
   - The Goal's Takes line does say the listener keeps today's update path. The plan should state that this half of D6 is deferred to farm-release-swap; at present it is silently dropped.
   - Evidence: card 9 bullet "The update path is unchanged"; record D6.

5. **LOW**: D1 tree hash. "A symlink's content is its target's bytes" is ambiguous.
   - Git's 120000 blob is the link's target path, what `os.Readlink` returns, not the bytes of the file it points to.
   - The ambiguity reaches `DiskTree` and `WritePluginTar` the same way.
   - `TestTreeHash` compares `DiskTree` with a git-mode listing that the test builds itself. If both follow the link, the test still passes while the hash differs from git's meaning.
   - A link to a directory would then fail to hash.
   - Evidence: card 2 `TreeFile` bullet; card 2 `TestTreeHash`.

6. **LOW**: other observation, D1/D6 together with the plugin's build-on-first-run binary.
   - `tools/deploy/main.go:313-314` says a plugin may build a binary inside its cache version directory.
   - `DiskTree` over `PluginCacheDir` would list that file. `Holds` would then be false on a receiver after the plugin's first run.
   - Each later offer would then mirror the plugin again and wipe the built binary.
   - No card states this, and no `TestHolds` row covers it.
   - Evidence: card 4 `Holds` bullet; `tools/deploy/main.go:313-314`.

**Per decision and criterion, the card and the test (no gap unless listed above)**
- D1:
  - Manifest, ed25519 and the refusals: card 2, `TestSignAndVerify`.
  - Tree hash: cards 2 and 4, `TestTreeHash` and `TestHolds`.
  - Serial: cards 2 and 12, `TestNextSerial` and `TestSignRelease`.
  - Hello serials recorded: card 9, `TestAnOfferedReleaseIsInstalled`.
  - Deploy refusal: card 12, `TestSignRelease`.
  - Verified-release check: card 4, `TestHolds`.
- D2: card 11, `TestBuildCommand_ProductionLymLinksStatically` (the container check is finding 2).
- D3: cards 3 and 5, `TestTrusted` and `TestRelease`.
- D6:
  - Install condition: card 8, `TestDecide`.
  - Steps, skip and refused record: card 8, `TestInstall`.
  - Probe: card 6, `TestProbe` (pass path only).
  - Down reasons and the event call: card 9, `TestAnOfferedReleaseIsInstalled`.
  - The drain waiting for the install, and the production hub-event wiring, have no test. Neither is a critical branch.
- D7:
  - Binary identity: cards 9 and 10, `TestAnOfferedReleaseIsInstalled` and `TestReplaceListener`.
  - Replacing start: card 10 (finding 1).
  - Deploy calls it: card 12, `TestStartListeners`.
- Review: the `lymrelease` package doc is on card 8, and the `tools/deploy` package doc on card 12. Code review reads both, so neither needs a test.

**Tool calls**
- Read `~/.claude/plugins/installed_plugins.json`, to confirm that card 4's `PluginInstalled` matches the record's real shape (key `name@marketplace`, entries carrying `version`). My context lacked the file's layout. It matches.
