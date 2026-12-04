```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing the diff's changes to the decision record's goal points and its added entry.

**Decisions**
- **G1** (Goal, Idea): give the farm runner a .NET SDK on PATH, the version the hub's local runs use, so the ten tests run on the farm.
- **G2** (Goal, Idea): prove it with whole `--host farm` runs of the tiers that hold them, showing none of the ten skip.
- **A1** (Added after Discussion, "Extra farm toolchains and proof runs"):
  - (a) a `gate.farm.toolchains` key, with `[dotnet]` for this hub;
  - (b) the listener provisions each named language from this machine's toolchain;
  - (c) a run gets each on PATH after the hub's toolchain, with its run settings;
  - (d) for dotnet, the run sends the NuGet packages the worktree's lock files name;
  - (e) a committed `packages.lock.json` for the three test packages under `internal/gatecli/testdata`;
  - (f) apt-lock failures of the nested test farm stay with the other task;
  - (g) proof: at most two calls after commit, `--tier tier1` and `--tier tier2`; if they run the installed lym, say so and count the in-tree tests as the proof.

**Changes and what they trace to**
- **C1** `gate.farm.toolchains` key (`internal/gateslot` config.go, keynames.go, template.yaml, config_test.go; gatecli `farm_test.go` template row): traces to A1(a).
- **C2** Listener resolves and provisions extras (gatecli `farm.go` `farmExtraToolchains`; farmlisten `provision.go` `Provision.Extras`, multi-distribution send, provision_frames_test.go): traces to A1(b) and G1.
- **C3** Relay names extras on every run (farmlisten `socket.go`): traces to A1(c).
- **C4** Farm spools several distributions (farmserve `connection.go`, `provision.go` `toolchainStream`, `discardToolchainStreams`; apt_integration and update_test call sites): forced by C2.
- **C5** System libraries of the extra language (farmserve `provisionPackages` and its test row): traces to G1, since `dotnet` fails at start without them. Forced by A1(c).
- **C6** Runner PATH, settings and GOFLAGS of extras, plus refusal when an extra is absent (farmserve `runner.go`): traces to A1(c).
- **C7** Dependency routing per language:
  - covers `farmwire.Dependency.Language`, `LanguageIn`, `DependencyStream`, `RunRequest.ExtraDependencies`;
  - covers farmserve `missingDependencies` and `layOutTree`, gatecli `farmDependencies`, `runFarmAttempt`, `splitMissingDependencies`, the `worktreeTree.goBinary` and farmroute.go changes, and the tests;
  - traces to A1(d).
- **C8** Wire shape and protocol bump (farmwire `provision.go`, `runmessages.go`, `messages.go` 8→9, `pairing_test.go`; farmlisten relay/socket/state tests naming protocol 9): forced by C2, C3 and C7.
- **C9** `internal/gatecli/dotnettestpackages/packages.lock.json` and README: trace to A1(e), at a different location (see finding 3).
- **C10** Docs (`docs/gate-farm.md`; doc.go of farmlisten, farmserve, farmwire): forced by C1 to C8.
- **Unrequested:** none. Every hunk traces to G1 or A1, or is an edit a traced change forces.

**Decisions and the changes that build them**
- **G1:** C2, C3, C5, C6, C7, C9. It is built only once the hub sets the key (see finding 2).
- **G2:** none. No whole farm run was made (finding 1).
- **A1(a):** C1 for the key. "this hub: [dotnet]" is not done (finding 2).
- **A1(b):** C2, C4.
- **A1(c):** C3, C6.
- **A1(d):** C7, C9.
- **A1(e):** C9, at another path (finding 3).
- **A1(f):** nothing changed, as the entry asks.
- **A1(g):** none. No call was made (finding 1).

**Findings**

1. **MEDIUM, scope.** `_lym/landing/summary.md`, `## Verification`: the proof runs A1(g) asks for were never made.
   - A1 asks for up to two calls after commit (`lym gate test --host farm --tier tier1` and `--tier tier2`), and only if those calls run the installed lym does it allow counting the in-tree tests as the proof.
   - The summary says "No whole farm run of the tiers that hold the ten tests was made for this change." It reasons that such a run would use the installed lym, so the calls were skipped rather than made and reported.
   - G2's "showing none of the ten skip" is therefore not shown in any form.
   - Evidence: decision-record.md lines 23–24 (A1 "Proof:" sentence), summary.md `## Verification` closing paragraph.
   - Fix: make the two calls one at a time in the foreground. Report in the change description what each ran (installed or branch build) and what it showed for the ten tests, then count the in-tree tests as the proof if it was the installed lym.

2. **LOW, decision.** `_lym/landing/summary.md`, `## Design decisions` ("The hub's own config is not part of this change"): A1's "(this hub: [dotnet])" is not carried out.
   - No gate config is tracked in the repository (`git ls-files` finds no `gate.yaml`), so the setting cannot land in the diff.
   - The summary defers it to a later `lym config gate --set farm.toolchains=[dotnet]`, which leaves G1 unmet on this hub after merge.
   - Unknown config keys only warn in configengine (`warnUnknownKeys`, `internal/configengine/config.go:263`), so setting the key would not break the installed build.
   - Evidence: decision-record.md A1 "(this hub: [dotnet])", summary.md `## Design decisions` fourth bullet.
   - Fix: leave the code as it is. Defer to the parent, who rules whether the run sets the hub key or it stays a step after merge.

3. **LOW, decision.** `internal/gatecli/dotnettestpackages/packages.lock.json`: the lock file sits outside the path A1 names, `internal/gatecli/testdata`.
   - The summary gives a sound reason: `skippedDirNames` in `internal/farmlisten/dependencies.go` holds `testdata`, so a lock file there is never read.
   - It does not name the move as an unrecorded parent correction, and the record carries no entry approving the new path.
   - Evidence: decision-record.md A1 "under internal/gatecli/testdata"; dependencies.go `skippedDirNames`; summary.md `## Design decisions` first bullet.
   - Fix: leave the file in place. Defer to the parent to record the location, since moving it under `testdata` would stop the farm from sending the packages.

**Throwaway repositories:** none created.

**Tool calls**
1. `git ls-files | grep gate.yaml` plus `git diff --stat`: to tell whether a hub gate config is tracked, which decides whether "this hub: [dotnet]" could land in the diff. My context did not show it.
