---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: docs/research/farm-dotnet-live-trial.md:8
    summary: The diff acts on fault 1 of the farm-dotnet-live-trial study, but the study's preamble and its index entry still say nothing has acted on it, against PATTERN-research-preamble.
    fix: "In docs/research/farm-dotnet-live-trial.md, keep `status: open` (fault 2 and a shared build on the farm stay open) and replace the `outcome` text at line 8 with: `open; the gate now prints why a tier run that --host farm or beam.gate_host asks the farm for stays on this machine, naming the rule, such as a set shared_build (farm-host-silent-local); a shared build on the farm and dotnet not starting on the farm are still open.` In docs/research/README.md line 241, replace the outcome line with the same text after `Outcome: `, keeping its opening `open;`, which cmd/lym/researchpreamble_test.go requires for an open study. Leave the rest of the report as it is."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/doc.go:509
    summary: The doc line and the asksForFarm comment promise the line for any call whose beam.gate_host names the farm, but placeOn is resolved only while both farm keys are set in a hub's own worktree, so a beam.gate_host farm call with gate.farm.enabled false, gate.farm.listen empty or a plain worktree still stays local silently.
    fix: "Narrow the claims to what the code does. In internal/gatecli/doc.go line 509, write: `A call whose --host names the farm, or whose beam.gate_host does while the farm is on in a hub's worktree, prints one line for each tier run these rules keep local.` (keep the backticks around --host and beam.gate_host as the paragraph does). In internal/gatecli/farmroute.go line 164, write: `// asksForFarm reports whether the call's --host names the farm, or the beam.gate_host it read while the farm was on does.` Line 510's example of a false gate.farm.enabled stays, since a --host farm call reaches it."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/gatecli/farmroute_integration_linux_test.go:102
    summary: No test pins the fixed behaviour, the stays-local line runGreenAware prints when the farm is asked for and a bar applies; TestFarmBar checks only the returned reason, so deleting the print or the asksForFarm gate passes every test.
    fix: "Add one row to the table of TestRunFarmFallsBackAndRerunsLocally. Give the table a `placeOn string` field set on the execution (`placeOn: tt.placeOn`) and a `tier gateslot.Tier` override merged into the run's tier, or a `noFarmTier bool` that sets `NoFarm: true`. The row: name `a tier kept off the farm under a farm host says why`, noFarm true (so the lease and wait-host assertions are skipped and no farm is started), noFarmTier true, placeOn beamsetting.GateHostFarm, wantLine `runs on this machine, not the farm: gate.tiers.tier6.farm is false`, wantLocal 1, wantRecords [\"passed\"]. A NoFarm tier avoids the shared-build step and the memory cap, which runWithSlots would otherwise run. Unverified: that the rig's other per-row assertions (the listing and the observer checks) hold for a run that never asks the farm; read the rest of the subtest body below line 238 before adding the row."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmroute.go:148
    summary: The other-counter case in farmBar is unreachable, since gateslot refuses any tier counter but go-json and vstest at load and the vet tier is built with go-json, yet the diff gives it a reason text and a test row for that impossible state.
    fix: "Delete the `case run.tier.Counter != counterGoJSON && run.tier.Counter != counterVSTest:` case and its return at internal/gatecli/farmroute.go:148-149, the row `a tier with another counter stays local` at internal/gatecli/farmroute_test.go:134-135, and the now-unused `tierCounterLeaf` constant at internal/gatecli/keynames.go:28. The doc comment's line 121 stays, as the load check keeps it true."
  - id: F5
    severity: LOW
    class: consistency
    origin: handler
    location: internal/gatecli/doc.go:509
    summary: The two added doc lines sit right before `Such a run waits on whichever of this machine's slots and the farm's...`, so that sentence's antecedent becomes a run kept local, which never waits on the farm.
    fix: "Move the two lines at internal/gatecli/doc.go:509-510 (as F2 rewords them) to just after the line `// Bound: with no farm up, or a tier that must stay local, the run acquires local slots exactly as with no farm.`, so `Such a run` again follows the sentences about a run the farm may take."
---

The diff turns the farm routing check into `farmBar`, which returns a reason, and prints that reason when the call asked for the farm.
The decision is unchanged: each conjunct of the old boolean maps to one case of the new switch, the counter clause splits into exactly its three false cases, and `NoFarm && host != farm` is the old `!NoFarm || host == farm` negated.
The line prints once per tier run and never doubles with the placement-fallback line, since that block runs only when `onFarm`.
The `Root-Cause:` trailer names the bool-only return, the defect the diff removes.
The notice in place of a refusal is a route the board entry allows, and the summary weighs the shared build on the farm as the entry asks.

### [BLOCKING] Research study acted on but its preamble and index entry left unchanged

**Location:** `docs/research/farm-dotnet-live-trial.md:8`, `docs/research/README.md:241`

**Issue:** The study's fault 1 is the board entry's "Seen" case: a `shared_build` tier stays local under `--host farm` and the gate says nothing.
The diff makes the gate say so, which acts on that study.
`PATTERN-research-preamble` requires a change that acts on a study to update its preamble and index entry in the same change; both still read `open; nothing has yet acted on the study.`

### [MEDIUM] beam.gate_host farm stays silent while the farm keys are unset

**Location:** `internal/gatecli/doc.go:509`, `internal/gatecli/farmroute.go:164`

**Issue:** `run.go:198` resolves `placeOn` through `gateHost` only when the call is in a hub's own worktree and both `gate.farm.enabled` and `gate.farm.listen` are set.
Otherwise `placeOn` stays empty, so `asksForFarm` is true only for `--host farm`.
The doc line, the `asksForFarm` comment and the commit message all say `beam.gate_host` naming the farm is enough, and use a false `gate.farm.enabled` as the example rule, which only `--host farm` reaches.

### [MEDIUM] The stays-local line has no test

**Location:** `internal/gatecli/farmroute_integration_linux_test.go:102`

**Issue:** The silent local run is the reported bug, and the testing rules ask a bug fix for a regression row.
`TestFarmBar` pins the reason text, but nothing reaches the `printLine` in `runGreenAware` or the `asksForFarm` gate.
The fallback test already asserts the same line form for the placement fallback, so one row there covers the new path.

### [LOW] Unreachable counter case gets a reason and a test row

**Location:** `internal/gatecli/farmroute.go:148`

**Issue:** `gateslot/tiers.go:303-309` refuses any counter outside go-json and vstest, and the vet tier is built with go-json at `gatecli/tiers.go:353`.
The old conjunct held the same dead check; the diff adds a message, a key constant and a test row for a state the code rules out.

### [LOW] Added doc lines break the next sentence's antecedent

**Location:** `internal/gatecli/doc.go:509`

**Issue:** `Such a run waits on whichever of this machine's slots and the farm's...` now follows the sentence about runs kept local, so it reads as if a local run waits on the farm.

## Rejected

- code-affected-set's LOW on `tierCounterLeaf` and `tierResultsLeaf` repeating `gateslot`'s literals: `gateslot`'s refusal literals are existing debt the diff does not touch, and the diff declares each leaf once, beside the package's other local tier leaves such as `tierDirLeaf` and `tierFilterLeaf`. F4 also removes `tierCounterLeaf`.
