```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each decision on one concrete case and checked the end state against the decision's own stated purpose.

**Decisions walked**
- **D1**, `internal/creelcli` claim choice moved to a pure function: purpose not met. `claimFor` makes no choice to move (finding 4).
- **D1/D2**, `refuseTentedMail`, a tented sender mailing an untented strand that is not an orch: purpose met. The order is `takesTentedMail` (pure), then `readStrands`, then `judgeReceiver`, which reads `StrandTented`. A facts struct with a "next read due" field can carry that order, and the words and way forward come from literals.
- **D3**, owner, hold and registry retry/no-op family: purpose already met before the change (finding 5).
- **D3**, board sync "clean tree and push owed": mostly not in scope (finding 6).
- **D3**, skip bypass "fold into `skipenv.go`'s test": purpose not met (finding 3).
- **D4**, `internal/creelcli` rig in the external test package: does not hold as written (finding 7).
- **D5**, `internal/creelcli` `TestCreelCLI` on one copied hub with the cross-hub post step: does not hold (finding 2).
- **D5 + D7**, merging `boardtest`'s `TestSync` into the engine sync flow, then `boardtest`'s own cap: broken (finding 1).
- **D6**, deleting `TestBoardWrites_UnderTheSkipVariables` once D8's map names it under the skip family: the bound passes while the rule is lost (finding 3).
- **D7**, `internal/boardcli` cap: met. Its builder sites are `hubforge.CopyHub`, `AddPair` and `AddPairWith`. `hubforge.Shape` is a composite literal, not a call, and `gitkit.HermeticGitEnv` is exempt.
- **D8**, `internal/slackengine`, a tier1 whole-package run: met. The package has no tier1 test, but `package_costs` still holds a tier 1 `latest` row with a `measured` time (neve, 0 git calls).
- **D9**, `TestIntakeClose` and `TestIntakeImport_UnclosedIssueReportsShortResultAndClosePayload` (`pattern/PATTERN-tent-exits.md:466`) folded into D5's intake table flow: met. D9's repoint clause covers it, and the D9 criterion follows the repointed name.

**Findings**

1. **BLOCKING · design** — D5 × D7, `internal/boardengine/boardtest`
   Merging `boardtest`'s `TestSync` into the engine's sync flow leaves `boardtest` with no fixture builder call site. D7's cap test there then always fails, and "the cap equals the count the cut leaves" would be 0.
   - Evidence: the only builder call in `boardtest` is `hubforge.CopyHub` at `internal/boardengine/boardtest/sync_test.go:31`. `gitkit.HermeticGitEnv` in `testmain_test.go:18` is exempt.
   - `RequireFixtureBuilderCap` fails on `RequireFloor(t, total, 1, …)` (`internal/testkit/scankit/buildercalls.go:89`).
   - Fix: either keep a hub flow in `boardtest` or drop D7's `boardtest` cap and its criterion.

2. **MEDIUM · design** — D5, `internal/creelcli` `TestCreelCLI`
   "Copies one hub and runs its steps in order over it" cannot hold the steps D5 itself keeps. The cross-hub post and read step, and the `hubs` listing steps, each build a second and third hub today, with their own shortname, registry record and daemon. One shared hub plus per-step daemons does not supply a second hub.
   - Evidence: `internal/creelcli/cli_test.go:361-363` (`newRig` copies a hub per call), `:513-523` (registry entries for `other.hub.Path` plus further `newRig`), `:620-621` (cross-hub step with its own rig).
   - Fix: D5 states how many hubs the flow copies and which steps share each.

3. **MEDIUM · design** — D3 / D6, `internal/boardengine/skipenv.go`
   Folding the skip-bypass cases into `skipenv_test.go` cannot carry what the tier1 cases assert, so D6 would delete a rule while D8's map names a holder that does not hold it.
   - `ApplySkipEnv` only maps the environment onto `Config` (`internal/boardengine/skipenv.go:13-21`).
   - The tier1 cases assert the writers' own skip branches:
     - `SetOwners` under `BOARD_SKIP_GIT` records the owner with HEAD left at the seed (`internal/boardengine/statuspushed_integration_test.go:189-209`).
     - `SetStatusPushed` under `BOARD_SKIP_PUSH` commits with nothing pushed (`:211-229`).
     - The branch itself is `if cfg.SkipGit || cfg.SkipPush { bolt.CommitWritten … }` (`internal/boardengine/ownerset.go`, `SetOwners`).
   - `ApplySkipEnv` also reads `os.Getenv`, so it is not pure.
   - Fix: these cases go to a D5 flow row, not to `skipenv_test.go`.

4. **MEDIUM · design** — D3 `internal/creelcli` families
   Neither named family holds a decision to move.
   - `claimFor` only reads the environment, `/proc/self/fd/0` and the parent's name (`internal/creelcli/cli.go:227-236`).
   - `RunHostMerge`, `TentHost`/`askHostGit` and `BrokerDial`/`BrokerClient` always go through the broker or `shuttleengines.Access` and choose nothing (`hostmerge.go:19-47`, `hostrecords.go:18-86`, `brokerdial.go:21-49`).
   - The tent-or-in-process choice lives in `shuttleengines.Access` and `fabricengine.InstallTentHost` (`pattern/PATTERN-strand-broker.md:15-21`, `pattern/PATTERN-tent-git-writes.md:333`), both outside scope.
   - Fix: D3 drops these families, or names the rule and file that hold one.

5. **LOW · consistency** — D3 `internal/boardengine` writers' retry and no-op family
   D3 lists this family as one to move, but most of it is already pure and table-tested, which D3 itself says is "only folded".
   - The retry decision `afterOwnerPush` is pure (`internal/boardengine/ownerplan.go:259-272`) and has rows in `TestBoardWrite_PullAndPushOutcomes` (`ownerplan_test.go:420`, `:506`).
   - The registry no-op is `Registry.apply`'s `changed` (`registrysetter.go:102-131`), tested by `TestRegistryCheck`.
   - Only the hold repeat check sits inline, in `WriteHold`'s write closure (`holdwrite.go:69-82`).
   - Fix: mark the family as fold, plus the one inline hold check.

6. **LOW · design** — D3 `internal/boardengine/sync.go`
   The "loop until clean" rule is fabric's, out of scope. `syncBoard` hands its step to `bolt.Sync`, which runs `coalescePush` in fabricengine (`internal/fabricengine/bolt.go:201-206`). What `sync.go` keeps is `committed || len(losses) > 0` (`sync.go:131`) and `settleOwedPush`'s entry-equality check (`sync.go:61-81`).
   - Fix: D3 names only those two, or folds the family.

7. **MEDIUM · design** — D4, `internal/creelcli`
   D4 puts each package's flows and rig in its external test package, but `internal/creelcli` has none. All 17 of its test files are `package creelcli`, and the rig `newRig` at `internal/creelcli/cli_test.go:361` is internal. Moving the flows means a new external package plus export members for the seams they use, which D4 and D6 do not account for.
   - Evidence: package clauses of the `internal/creelcli/*_test.go` files.
   - Fix: D4 exempts `internal/creelcli`, or states the export members it adds.

**Tool calls**
1. Grepped `boardtest` for its builder call sites and the test files' package clauses: the manifest had per-package counts only, not file and line or package names.
2. Grepped `internal/creelcli/cli_test.go` for `newRig`, hub copies and registry use: the manifest listed subtest names but not how each subtest gets its hubs.
3. Read `internal/boardengine/statuspushed_integration_test.go:185-230` and `fabricengine`'s `Bolt.Sync`: the manifest held neither the skip cases' assertions nor where the sync loop lives.

No throwaway repository was created.
