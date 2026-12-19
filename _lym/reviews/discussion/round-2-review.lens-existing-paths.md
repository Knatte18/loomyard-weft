```yaml
lens: existing-paths
outcome: reported
```

Task: the existing-paths lens over the decision record. For each state or invariant a decision introduces or changes, I traced the code paths that also write, reset or read it.

**Paths traced, per decision:**

- **D6, `Deps.Queue` nil.** Finalize's own calls (`Queue.Join`, `Queue.Remove` in `pushParent`) are all guarded by `Queue != nil`, and no other path writes a member entry for this run. Survives.
- **D6, `parentlock.Store.Alive` nil.** `Store.alive` falls through to `ProcessAlive`, which reads the pid and start time from `/proc`. An owner naming the test process reads as live. Survives (`internal/parentlock/store.go:94-124`).
- **D6, `Shuttle` set to a `tmuxrec.IdleSession` runner.** Production also reads the runner through `VerifyHold` (`runner.PauseGeometry()`) and `EnginesRun` (`internal/loomcli/landingdeps.go:322-324`). Those are seams `newLandingDeps` fills itself, and the record fixes neither. The flow reaches no conflict, so the resolver never drives the runner. Survives.
- **D6, the gate seams.** `VerifyCommand`, `GateTiers`, `GateRunsWhole` and `GateNarrowingTrusted` are filled in production by closures over the exported `gateslot.LoadConfig` (`internal/loomcli/roundgate.go:40-106`). A rig can repeat them over config written with `configengine.Set`. Survives.
- **D6, `LandLocally` and the ledger landing.** The production helper `landLocally` (`internal/loomcli/landingdeps.go:928-947`) does three things:
  - it calls the unexported `recordHeldLanding`, which takes `fabricengine.HoldPairPushLock`, runs `commitRunStatus`, then `oldestHeldRecords`, then `writeLedgerLanding`;
  - it calls the unexported `markPushNow`;
  - it calls `runpusher.RestartPusher(runpusher.Start(pair))`, and `runpusher.Start` starts the pair's pusher process unless `FABRIC_SKIP_GIT` or `FABRIC_SKIP_PUSH` is set (`internal/runpusher/start.go:90`, `:150-155`).

  D6's rule only says the closure repeats the exported calls the helper makes. It does not say what happens to a helper that also makes unexported calls. Breaks: see finding 1.
- **D6, `ParentOwner` and `HandOver`.** These go through the unexported `primeOfHub` and `parentPairLocation`, then the exported `hubgeom.ParentOf`, `boardengine.ReadOwners` and `pairteardown.HandOver`. That is the same mixed exported/unexported shape as `LandLocally`, and on the alone path it is reached only when an owner is set. Survives only if the flow leaves them nil; the record does not say which.
- **D5, a rig in `package gitrepo` with exported names.** Its external tests see the names, and `gitkit` does not import `gitrepo` (`go list -deps` gave 0). Survives.
- **D7, gitrepo's builder cap.** `RequireFixtureBuilderCap` counts `gitkit` calls (`internal/testkit/scankit/buildercalls.go:18-21`). Survives.
- **D8, the test-count ratchet and a new package.** `readTestCounts` gives a package that is new at its import path a base equal to the test counts of files renamed into it, which is 0 for `internal/landingcore` (`internal/gatecli/testcounts.go:139-145`). `checkTestCounts` then fails every call that holds a `landingcore` test until a raise names the package. D8's raise trigger covers a package "whose test count rises before its deletion card lands", and D9 gives `landingcore` no deletion card. Breaks: see finding 2.
- **D8, the raise drops cost baselines until landing.** This matches PATTERN-test-speed ("The rise also drops the package's cost baselines until the landing"), and the figures are read from `latest`. Survives.
- **Constraints: the file-length ratchet and `envkit.LandingDeps`.** Both are stated in the record. Survives.

**Findings:**

1. **BLOCKING, design.** Location: `_lym/discussion/decision-record.md:145-146` (D6, `landingshed` bullet). Evidence: `internal/loomcli/landingdeps.go:928-1000`; `internal/runpusher/start.go:90-92`, `:141-156`.
   - Summary: the flow's named "ledger landing" goes through `LandLocally`. Its production helper mixes unexported steps (the pair push lock, the status commit, the oldest-held-records choice, the ledger write, the push-now mark) with `runpusher.Start`, which spawns a background pusher process.
   - D6's rule, "a closure over the exported calls that helper makes", has three problems here:
     - it does not decide whether the flow hand-copies that sequence, which would be a hand-written seam simulating `loomcli` under PATTERN-test-stand-ins;
     - it does not decide whether the flow ends short, which drops the ledger landing D6 names;
     - it does not decide how the flow keeps `runpusher.Start` from leaving a detached pusher behind, through the skip env or otherwise.
   - Fix: D6 states which choice applies to `LandLocally`.
     - Either the flow stops at the hand-off with `LandLocally` nil, which makes `decideHandOff` take the records-push branch, and the "ledger landing" leaves the flow's list;
     - or `loomcli` exports the builder, the flow runs it, and D6 says how the pusher start is suppressed.

2. **MEDIUM, design.** Location: `_lym/discussion/decision-record.md:199-200` (D8, the raise sentence). Evidence: `internal/gatecli/testcounts.go:139-145` and `:28-47`.
   - Summary: `internal/landingcore` (new) has a merge-base test count of 0. The card that adds its first test fails the tier run with a test-count finding. D8's raise covers only packages that rise before their deletion card, and `landingcore` has none, so the record says nothing about raising it.
   - Fix: D8 says the card that adds `landingcore`'s first test raises the package with `lym gate baseline raise internal/landingcore --reason <why>`.

No throwaway repository created.

Tool calls:
- Read `internal/gatecli/testcounts.go:130-175` and `internal/runpusher/start.go`'s `Start`: my context lacked how a new package's base count is set, and whether `Start` spawns a process.
