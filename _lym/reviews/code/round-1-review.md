---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/gatecli/farmdotnet_integration_linux_test.go#newDotnetFarmRig
    summary: "The entry's second point is not built: the three upkeep tests that start a test farm of their own (TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks, TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests, TestFarmRunOfADotnetFixtureOnARootModeFarmUnderUmask077PassesItsTests) were neither shown to pass inside a farm run nor given a skip naming why they cannot; they skip there today only for 'dotnet is not on PATH', and the change description defers the question to other work"
    fix: "Two choices, the parent's to make. (a) Accept the gap: the parent records an added decision that the entry's demand on upkeep tests starting a test farm is deferred until dotnet is on the farm, with the dotnet skip standing in until then; the target then changes nothing. (b) Build it: in newDotnetFarmRig (internal/gatecli/farmdotnet_integration_linux_test.go:166), before the farm rig is built, skip with a reason that names why a test farm cannot start inside a farm run (such as a nested root-mode farm needing subordinate ranges the runner's user namespace lacks). Unverified: whether a farm run exposes an environment marker the test can read to know it runs on the farm; no such marker was read in internal/farmserve, so (b) may first need one added there."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/gateslot/template.yaml:17
    summary: "Four statements of the old placement rule outside the diff still say only the call's own --host overrides gate.tiers.<tier>.farm: false and beam.gate_host, which is now wrong for an upkeep call with no --host: the template's farm key description, internal/gateslot/doc.go:159, internal/dobbyengine/template.yaml:13 and the testRequest.host field doc at internal/gatecli/cli.go:225"
    fix: "In internal/gateslot/template.yaml:17, change the farm key's text to: farm (false keeps the tier's runs on the calling machine whatever beam.gate_host says, while a call's --host farm, or a call of the upkeep key with no --host, still sends them to the farm; default true). In internal/gateslot/doc.go:159, end the sentence: keeps its runs off the farm unless a call's own host names the farm, or the call runs UpkeepGateKey with no host of its own. In internal/dobbyengine/template.yaml:13, change 'lym gate test --host overrides it for one call' to 'lym gate test --host overrides it for one call, and a call of the upkeep gate key with no --host places as farm whatever it says'. In internal/gatecli/cli.go:225, change the host field comment to: Empty places an upkeep call as farm, reads beam.gate_host for any other call in the hub's own worktree with the farm on, and places as auto elsewhere."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-affected-set
    location: contracts/stencils/beam/beam-fragment-board-tidy-upkeep.md:7
    summary: "An upkeep farm pass whose tests skipped for a missing program prints toolSkipLine's 'way forward: re-run the same command with --host local' to the board-tidy agent, whose upkeep step says nothing of that line, so the agent may rerun the upkeep tiers on the hub's machine, the load the entry removes"
    fix: "In contracts/stencils/beam/beam-fragment-board-tidy-upkeep.md, after the line 'When the call answers `done: false`, run the same command again in a turn that does nothing else.', add a line: 'A line naming tests skipped for a program not on the farm's PATH is no failure: file no note for it and do not run the call again with another --host.' Unverified: whether the stencil's rendering test pins its text; run the package that renders TidyPrompt in internal/dobbyengine after the edit."
  - id: F4
    severity: LOW
    class: decision
    origin: handler
    location: internal/gatecli/farmroute.go:338
    summary: "The parent accepted an upkeep farm pass whose tests skipped for 'dotnet is not on PATH' while dotnet is not yet on the farm; the code keeps such a pass for a skip on any program missingToolSkip matches, and keeps it for good, once dotnet is on the farm too"
    fix: "Two choices, the parent's to make. (a) Accept the wider rule: the parent records that every missing-program skip of an upkeep farm pass stands, with no end date; the target changes nothing. (b) Narrow it: the parent names the end condition, and the fixer ties toolSkipsStand to it. Narrowing to dotnet by name is not open to the fixer: PATTERN-code-conventions bars a hard-coded language, so a narrowing needs a config key or a farm-reported toolchain list that the parent rules on."
  - id: F5
    severity: LOW
    class: consistency
    origin: handler
    location: docs/gate-farm.md:144
    summary: "docs/gate-farm.md says the upkeep checks run on the hub's machine only while no farm is up or when --host names it, and that a missing-program skip is not run again there; the code still keeps an upkeep run local on its other bars, a farm dependency it cannot send, and a farm attempt with no verdict, a shortage, a runner crash or a slice-pressure stop, and an upkeep call with --host farm still reruns a pass with such skips here; farmdoc.go:125 likewise says 'an upkeep call' prints a barred run's cause where only one with no --host does"
    fix: "In docs/gate-farm.md, replace lines 144-145 with: 'they run on the hub's machine while no farm is up, when the call's own `--host` names it, or when a bar or a failed farm attempt keeps any tier run there.' then 'On such a call with no `--host`, an upkeep test that skips on the farm for a program not on its PATH stays skipped there, named in the call's output, and is not run again on the hub's machine.' In internal/gatecli/farmdoc.go:125, change 'or an upkeep call;' to 'or an upkeep call with no `--host`;'."
  - id: F6
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:40
    summary: "The change description claims 'The Go tests that start a test farm already pass in farm runs' with no figure, log or test that shows it, and no Go test marked for the upkeep key starts a test farm, so the claim bears on nothing the change touches"
    fix: "In _lym/landing/summary.md, under '## Design decisions', delete the sentence 'The Go tests that start a test farm already pass in farm runs.'"
  - id: F7
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:49
    summary: "The Merge danger door is two-way while the diff changes what gate.tiers.<tier>.farm: false and beam.gate_host mean for an upkeep call with no --host, which the rubric names as grounds against a two-way call"
    fix: "In _lym/landing/summary.md, under '## Merge danger', change the line '**Door:** two-way' to '**Door:** one-way'."
---

The change does what the entry's first point asks: an upkeep call with no `--host` places as farm, its tiers pass a tier's `farm: false`, and a passing farm attempt whose tests skipped for a missing program stands on the farm.
The correctness and tests lenses found no defect in the changed code; every new expected value is a literal, and the new tests are rows or one new table over a function that had none.
What remains is the entry's second point, statements of the old rule left outside the diff, and claims in the change description.

### [MEDIUM] The upkeep tests that start a test farm are left as they were

**Location:** `internal/gatecli/farmdotnet_integration_linux_test.go#newDotnetFarmRig`

**Issue:** The board entry asks that upkeep tests starting a test farm of their own pass when the call runs on the farm, or carry a skip naming why.
Three tier1 and tier2 tests marked `//lym:only upkeep` start one, all through `newDotnetFarmRig`, which skips only for "dotnet is not on PATH".
The parent's added entry accepts keeping a farm pass with that skip while dotnet is not on the farm; it does not drop the entry's demand for the time after.
The change description says whether they pass inside a farm run depends on other work, so the point is deferred by the writer alone, with no record of the parent's.

### [MEDIUM] Four statements of the old placement rule are stale

**Location:** `internal/gateslot/template.yaml:17`

**Issue:** The shipped `farm` key description, the `gateslot` package doc, the `gate_host` template comment and the `testRequest.host` field doc each still name the call's own `--host` as the one override.
An upkeep call with no `--host` now overrides both settings.
The template text is what an operator reads to learn what the key does.

### [LOW] The board-tidy step gives no rule for the skip line it now meets

**Location:** `contracts/stencils/beam/beam-fragment-board-tidy-upkeep.md:7`

**Issue:** `report` prints `toolSkipLine` after a standing upkeep pass with missing-program skips, and that line's way forward is `--host local`.
The upkeep step tells the agent what to do with failures and refusals only, so an agent that follows the way forward puts the upkeep tiers back on the hub's machine.

### [LOW] The kept skips reach past what the parent accepted

**Location:** `internal/gatecli/farmroute.go:338`

**Issue:** `toolSkipsStand` is `upkeepOnFarm(e.request)`, so any skip `missingToolSkip` matches stands on an upkeep call, for good.
The parent's entry accepts dotnet's skip while dotnet is not on the farm.
Narrowing by the program's name would hard-code a language, so the choice is the parent's.

### [LOW] The farm doc overstates when upkeep runs stay on the hub's machine

**Location:** `docs/gate-farm.md:144`

**Issue:** "only while no farm is up, or when the call's own `--host` names it" leaves out the bars and the farm-attempt reruns that still keep an upkeep run local with a farm up, and the skip sentence holds only for a call with no `--host`.
`farmdoc.go:125` drops the same qualifier.

### [LOW] An unsupported claim in the change description

**Location:** `_lym/landing/summary.md:40`

**Issue:** "The Go tests that start a test farm already pass in farm runs" carries no figure or sign that a command reached that path, and no upkeep-marked Go test starts a farm.

### [LOW] The Merge danger door

**Location:** `_lym/landing/summary.md:49`

**Issue:** The rubric makes a `two-way` call a finding when the diff changes what a config setting means, and this diff changes what `gate.tiers.<tier>.farm: false` and `beam.gate_host` mean for an upkeep call.
The door spec reads one-way as a change a revert does not undo, and a revert would undo this one; the rubric governs here, and the finding stays LOW for that reason.

## Rejected

- A BLOCKING `PATTERN-config-layers` finding for shipping no `configreg.Reinterpretation`: the change adds a call-level override beside `--host farm`, as the earlier `shared_build` placement change did with none, and no hub value is rewritten or read differently by a loader, so no reinterpretation applies.
- The code-affected-set lens's MEDIUM severity on the skip line: the step never tells the agent to follow way-forward lines, so the rerun is a risk and not a shown path; kept at LOW as F3.
