```yaml
lens: affected-set
outcome: reported
```

Lens affected-set: for each output, string, file shape or behaviour a card changes, I found what reads or asserts it and checked which cards cover it.

**Affected sets and covering cards**

- **Card 1, `RequiredTier` accepting `tiercheck`.** The only production reader of the tier import path is `internal/impactset/guards.go:32,258`. `tierlint`, `FileTier`, `HoldsTierTest`, tiertags (`cmd/lym/tiertags_test.go:28`) and tierpurity (`cmd/lym/tierpurity_test.go:199`) all go through it. Card 1 covers the set.
- **Card 1, `tierlint.WayForward` text.** Readers are `internal/loomcli/linttiers.go:48`, `internal/gatecli/failurereport.go:52` and `internal/gatecli/failurereport_integration_test.go:104`, all by name. Covered.
- **Card 10, `lymdirs` taking 14 values from `netdirs`.** The "zero-import leaf" text is at `docs/overview.md:405` and in `internal/lymdirs/doc.go`; card 10 covers both. The leaf tests of `lymcwd`, `gitkit`, `githubclient` and `fabriclayout` list `lymdirs` as an allowed direct import and check no closure, so they hold. Each of the 14 edited names has a reader outside the moved packages. Covered.
- **Card 16, deleting 12 names.** A repo-wide grep finds readers only in the moved packages, `internal/lymdirs` and `pattern/PATTERN-lym-files.md:125-131`. Cards 14, 15 and 16 cover them.
- **Card 11, the `UserDirs(state)` signature.** All call sites are listed:
  - `gatecli`: `farm.go:221` `farmReleaseMachine`, `farmpeer.go:28/65/155` (`resolvePeer`, `keptOffEntries`, `reapprovalSteps`), `farmssh.go:102/362/704` (`peerKeyPath`, `peerForward`, `runFarmStart`)
  - `machinecli`: `cli.go:158` `productionDeps`, `farmserver.go:63/74` (`readPeerRecord`, `spawnOwnUserServer`)
  - `peercli`: `link.go:47` `liveHubs`, `cli.go:76` `productionDirs`
  - `cmd/lym`: `farmownuser.go:113`, `farmwatch.go:24`
  - `tools/deploy/main.go:54`
  - `peerengine/dirs.go:38`

  Covered.
- **Card 12, the contract test move.** It imports `releasekit` (`installed_contract_test.go:13,21,49`), which card 14's `internal/farmlisten#` target and its grep rewrite. Covered.
- **Card 13, farmcore's import path.** The importers are `peerengine`, `peercli`, `gateslot`, `farmserve` and `gatecli`, the five listed. `docs/overview.md:326` and `pattern/PATTERN-leaf-packages.md:194` are covered.
- **Card 14, lymrelease and releasekit paths.** The importers are `farmlisten` (`release`, `repin`, `run`, `update` and their tests, including the `update_test.go:3` header), `farmkit/peers.go:11,13`, farmserve's tests, `machinecli`, `peercli`, `quarrycli`, `gatecli`, `tools/deploy`, `fslink/linkcalls_enforcement_test.go`, `PATTERN-cli-cobra.md:71`, `PATTERN-lym-files.md:238` and `docs/overview.md:327,1230`. Covered, apart from the import-line gap in the second finding below.
- **Card 15, the peerengine path.** The importers are `cmd/lym/farm.go:26`, `farmownuser.go:24`, `farmwatch.go:15`, `viewcli/farm.go:25`, `farmkit/peers.go:12`, `farmkit/probes.go:12`, `spawnobservability_test.go:78`, peercli, gatecli, machinecli, farmserve, `PATTERN-cli-cobra.md:82` and `docs/overview.md:401-402`. Covered.
- **Card 21, the scans over `lymnet/`.** The rooted scans are covered. The unrooted whole-tree walks already reach `lymnet/` because `scankit.go:267-269` makes empty Roots mean the module root. Cards 3 and 21 cover only the hermetic, tmux, bare-temp and fslink scans and `bannedTokens`. The failure lines of the other walks are not adjusted (first finding below).
- **Card 14, the reworded probe log lines.** No test asserts their text. No set.

**Findings**

1. **MEDIUM, consistency.** Location: cards 3 and 21, the method of choosing scans. Summary: whole-tree scans with no Roots already walk `lymnet/`, and D7 requires that they apply the module's owners, but their failure lines still name lym's owners.
   - Missed members:
     - `cmd/lym/tolerantrecords_test.go:40`, whose fix line is "rewrite the record through internal/state" where a module file needs `records`
     - `cmd/lym/tierpurity_test.go:202` and `:218`, whose fix lines say "tiergate.Require" where a module file needs `tiercheck.Require`
   - Card 21's own search (`Roots:|ScanRoots|LengthRoots`) cannot find unrooted walks, so the set was never enumerated.
   - Evidence: `internal/testkit/scankit/scankit.go:267-269`, `cmd/lym/tolerantrecords_test.go:82`, `cmd/lym/tierpurity_test.go:118`.
   - Fix: add an enumeration of the `scankit.Walk(t, scankit.Options{...})` calls with no Roots to card 21. Each one whose line names a lym owner names the module's counterpart for a file under `lymnet/`.

2. **LOW, consistency.** Location: card 11 (`cmd/lym#farmOwnUserOptions`, `cmd/lym#farmWatchCommand`, the gatecli, machinecli and peercli members, `tools/deploy#run`) and card 14 (`cmd/lym#farmOwnUserOptions`). Summary: these cards change import blocks, but their targets are only the member glyphs, and the import lines lie outside those members.
   - Card 11 adds the `internal/netstate` import and `lymtemp` in each re-pointed file.
   - Card 14 rewrites the `lymrelease` import at `cmd/lym/farmownuser.go:22`. Card 15 only later lists `cmd/lym/farmownuser.go` whole.
   - Whether a member target admits a change to its file's imports was not checked here.
   - Evidence: `cmd/lym/farmownuser.go:22,24`, `cmd/lym/farmwatch.go:15`.
   - Fix: confirm that a member glyph's scope covers its file's import block. If it does not, add the file self glyphs.

No throwaway repositories created.

Tool calls:
1. Repo-wide grep for the moved paths, the `UserDirs` callers and the `WayForward` readers: the manifest had no repo-wide reader set for these.
2. Per-file split of the moved-path references, farmcore's importers and lymdirs leaf references: needed to map each reference to a card.
3. lymdirs "zero-import" claims, the leaf tests' `lymdirs` lines and the function enclosing each `UserDirs` call: needed to check card 11's member list and card 10's doc set.
4. The lymcwd enforcement bans, tolerantrecords' fix line and `UserDirs` in the moved tests: unrooted scans one hop beyond the manifest.
5. Tier import readers, probe log assertions and the contract test's references: needed for cards 1, 12 and 14.
6. How the package-list git guards choose their packages: needed to judge whether card 21's search misses them. It does not; each scans a single package.
