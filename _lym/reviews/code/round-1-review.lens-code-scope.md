```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I mapped each change in the diff to a goal point of the board entry and checked whether every goal point is built.

**Goal points.** The answer key is a decision record alone with no `Added after Discussion` entries, so the points are taken from `## Goal`:
- **G1:** D1's check and report steps.
- **G2:** all of D4, including moving the Debian name check.
- **G3:** all of D5.
- **G4:** D6's checks.
- **G5:** D7's runner rule.
- **G6:** the Delivers and Exports items: githubclient's exported token reader, the `PATTERN-cli-cobra` background naming `machinesetup`, and the sandbox-coverage exemption in `cmd/lym`.

**Per change:**
- **C1** traces to G2: the langtable machine block (`machine.go`, the `Row.Machine` field, `parseRow`, `languages.yaml` blocks, `doc.go`), the refusal rows in `TestParse_RefusesAMalformedTable`, and `TestShipped_MachineBlockOfEachRow`.
- **C2** traces to G2: the Debian name check moves to `langtable.IsDebianPackageName`, and `farmssh.go`'s `farmSetupPackages` calls it. The edit to `farmmachine.go`'s `machineSetupPackages` is forced, because deleting `debianPackagePattern` leaves it without the variable.
- **C3** traces to G4 and G6: `githubclient.CheckToken` and its `doc.go` line.
- **C4** traces to G1, G3, G4 and G5: package `internal/machinesetup` (`doc.go`, `items.go`, `probe.go`, `report.go`, `report_test.go`, `testmain_test.go`).
- **C5** traces to G1, G3 and G4: the `machinecli` setup verb (`setup.go` with `runSetup`, `setupDeps` and `hubSetupNeeds`; flag and audience wiring in `cli.go`; `setup_test.go`). Splitting `registeredAccounts` out is forced by D6's accounts read. The changed Short and Long text and the `doc.go` section are docs the new verb forces.
- **C6** traces to G6: the sandbox-coverage exemption in `cmd/lym`.
- **C7** traces to G6: the `PATTERN-cli-cobra` background.
- **C8** is forced by C1 and C5: `docs/languages.md` (machine block section, step 8) and `docs/overview.md` (package and verb lines) would otherwise be stale.
- **C9** is forced by a repository rule: the preamble and index entry of `docs/research/harness-gap-survey.md` and `docs/research/README.md`. `PATTERN-research-preamble` requires them, and this change acts on the survey's gap 5, "A setup check for a new machine." (`docs/research/harness-gap-survey.md:171`).
- **C10** traces to no goal point: two extra parser refusals in `parseMachine`, a program with no name and a `bin_dir` that is not a valid relative slash path. See finding 1.

**Per goal point:**
- **G1:** built by C4 and C5.
- **G2:** built by C1 and C2.
- **G3:** built by C5 (`liveHubEntries`, `primeOfHub`, `hubgeom.OwnSettingDirs`, `gateslot` and `shuttleengine` `LoadConfig`) and C4 (warnings, one item per program across hubs).
- **G4:** built by C3, C4 and C5.
- **G5:** built by C4 (`RunProbe` and the `Deps` seams). git's version line goes through `gitexec.VersionLine`, which the change description explains; whether that holds is not a scope question.
- **G6:** built by C3, C6 and C7.

No goal point is left unbuilt.

**Findings:**

1. **LOW, scope.** Location: `internal/langtable/machine.go:72-73,85-86` (diff piece 006, lines 329-330 and 342-343). `parseMachine` adds two refusals that D4's list does not name: a program with no name, and a `bin_dir` that fails `fs.ValidPath` or is `.`. Their messages are "its machine block holds a program with no name" and "has the bin_dir %q; want a slash path under the home directory". D4 lists exactly five refusals: both routes, no `docs`, `install` without `bin_dir`, no route and no `requires`, and a bad `apt` name. Nothing tests the extra two, and no `Pattern-Departure:` trailer explains them. Fix: either drop the two refusals, or keep them as guards and get them recorded in the answer key. Evidence: decision record D4, the "The parser refuses ..." sentence; `machine.go` in diff piece 006, lines 319-343.

Tool calls:
1. A grep of `docs/research/harness-gap-survey.md` for gap 5's heading. My context had only the preamble hunk, and I needed to confirm the survey's gap 5 is this setup check before calling C9 forced by `PATTERN-research-preamble`.

I created no throwaway repository.
