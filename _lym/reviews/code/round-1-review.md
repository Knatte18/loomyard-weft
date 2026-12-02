---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/gateslot/config.go#decodeFarmTierParallel
    summary: gate.farm.tier_parallel changes meaning from tier-to-count to farm-to-tier-to-count with no configreg.Reinterpretation and no Pattern-Departure trailer, against PATTERN-config-layers
    fix: "Add a gate reinterpretation that flags a hub base file whose farm.tier_parallel holds a tier-only entry (a scalar value directly under farm.tier_parallel), with a way forward naming the per-farm form gate.farm.tier_parallel.<farm machine>.<tier>. Model it on the gate module's existing flag-style reinterpretation: an ID constant and a Rewrite function in internal/gateslot beside FlagRiskProfileSettings and RiskProfileSettingsReinterpretationID, appended to the gate entry's Reinterpretations list in internal/configreg/configreg.go:162. The rewrite cannot move the counts under a machine name, since the hub file does not know the farm's name, so it flags rather than rewrites. Unverified: the exact signature of FlagRiskProfileSettings, which this review saw only at its registration."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gateslot/config.go:229
    summary: the farm machine is now the open-map entry, which layers carry whole, so a machine-layer override of one tier's count on a farm silently drops the hub file's other tier counts for that farm
    fix: "Make the per-tier count the unit the layers merge, not the farm's whole mapping, so a machine file setting farm.tier_parallel.septim.tier1 keeps a hub file's farm.tier_parallel.septim.tier2. Unverified: whether yamlengine's openMaps paths can name the level under each farm (internal/yamlengine/layers.go:25-27 matches openMaps by exact path). If they cannot, document instead, in docs/gate-farm.md, the gateslot doc.go paragraph on gate.farm.tier_parallel and the template.yaml comment, that a layer's entry for a farm replaces that farm's whole tier mapping from the layer below, so the machine file sets every tier count it wants for that farm."
  - id: F3
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/gateslot/config.go:480
    summary: the refusal of a tier-only entry names the example key gate.farm.tier_parallel.tier1.tier1, presenting the tier name as the farm machine's name, so the one migration message points the wrong way
    fix: "In decodeFarmTierParallel's mapping refusal, name the per-farm form with placeholders, keyName(FarmTierParallelKey) + \".<farm machine>.<tier>\" (or the entry's own tier name in the tier position: keyName(FarmTierParallelKey + \".<farm machine>.\" + farm)), not keyName(farmKey). Update the expected text of the \"farm tier_parallel keyed by tier alone\" row in internal/gateslot/config_test.go:380-383 to the new wording."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/farmserve/update_test.go#TestACallerRefusedForAWhileIsClosedWhenTheRefusalLifts
    summary: the retry close after swap's two rename failures, the defect the Root-Cause trailer names, has no test; dropping p.conn.closeAt(retryAt) in await or returning a zero retryAt from swap fails nothing
    fix: "Add a case that drives await through a probe that passes and a rename in swap that fails (for example, an install directory where the rename of the received binary to selfexec.FarmBinaryName fails), and assert the caller's connection closes once the injected After returns, with the wait updateRetryAfter. Unverified: a seam that makes the probe pass in a tier-0 test; TestAnUpdateHoldsOffTheMachinesProvisions (update_test.go:394) is the nearest test that drives await and may hold one. If no seam exists, raise it to the parent as a No test seam record instead."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/farmserve/update.go:401
    summary: swap's doc says a refusal whose cause lies on the farm machine is not recorded for good, but probe's chmod failure, a farm-machine cause, is recorded for good through the probe branch
    fix: "Reword swap's doc lines 401-403 to name the refusals that are not recorded for good by what they are: a failed rename of the server's own binary or of the received one. Leave probe's chmod branch as it is."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/lymdirs/dirs.go:229
    summary: the FarmUpdateRecordName doc still says the record keeps the build it last refused, while it now keeps each build refused for good within a bound
    fix: "Change the second half of the doc at internal/lymdirs/dirs.go:229 to: when it last put one in place, and each build it refused for good, with its cause, within a bound."
  - id: F7
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:70
    summary: the blast radius farm names less than the diff can break; a per-farm gate.farm.tier_parallel entry in the hub file fails the whole gate config load of an older build, which the summary's own last line says, so every gate run on that machine breaks
    fix: "Change the line to **Blast radius:** gate"
---

### [BLOCKING] The reshaped `gate.farm.tier_parallel` ships no reinterpretation

**Location:** `internal/gateslot/config.go#decodeFarmTierParallel`, registration at `internal/configreg/configreg.go:162`

**Issue:** `PATTERN-config-layers` requires a binary that changes a hub config value's meaning to carry a `configreg.Reinterpretation` that rewrites the value or flags it with a way forward.
The diff changes the key's shape from tier-to-count to farm-machine-to-tier-to-count, and a hub file in the old shape now fails the strict load, so every gate run of that hub fails.
The change description justifies the omission with "no hub file sets it" (`_lym/landing/summary.md:48-50`).
That claim holds for this hub's `gate.yaml`, which has no `tier_parallel` under `farm`, but the PATTERN entry grants no such exception, and no commit carries a `Pattern-Departure:` trailer.
The gate module already registers a flag-style reinterpretation, so the pattern has a direct precedent.

### [MEDIUM] A machine override for one tier of a farm drops the farm's other tier counts

**Location:** `internal/gateslot/config.go:229`, with the open-map list at `internal/gateslot/config.go:199`

**Issue:** `yamlengine.Merge` carries each key at an open-map path whole (`internal/yamlengine/layers.go:39`).
Before the diff, the keys at `farm.tier_parallel` were tiers, so a machine-layer `tier1: 16` over a hub `{tier1: 8, tier2: 4}` kept `tier2`.
Now the keys are farm machines: a machine-layer `{septim: {tier1: 16}}` replaces the hub's `{septim: {tier1: 8, tier2: 4}}` whole, and `tier2` falls back to the thread count with no warning.
The docs and template say the key "takes a machine override" with no mention of this.

### [MEDIUM] The tier-only refusal names a misleading example key

**Location:** `internal/gateslot/config.go:480`

**Issue:** `farmKey` is built from the refused entry's own key, which in the old shape is a tier name.
So `farm: {tier_parallel: {tier1: 8}}` is told to use "such as gate.farm.tier_parallel.tier1.tier1", which puts the tier where the farm machine's name belongs.
This message is the only guidance an operator gets when the old shape is refused, and `config_test.go:381-382` pins the misleading text.

### [MEDIUM] The retry close after a failed rename in `swap` is untested

**Location:** `internal/farmserve/update_test.go#TestACallerRefusedForAWhileIsClosedWhenTheRefusalLifts`

**Issue:** The `Root-Cause:` trailer of a9680ef names the defect: a refusal for a cause on the farm machine left the connection open, so no update was resent.
The new table row reaches only `begin`'s `CreateTemp` failure.
The two `swap` rename failures return `retryAt`, and `await` closes the connection at it (`update.go:333-337`), but no test fails if either step is dropped.

### [LOW] `swap`'s doc overstates which refusals stay unrecorded

**Location:** `internal/farmserve/update.go:401`

**Issue:** The doc says a refusal whose cause lies on the farm machine is not recorded for good.
`probe`'s `os.Chmod` failure (`update.go:446-447`) is such a cause, and it returns through the probe branch, which `swap` records for good.

### [LOW] `FarmUpdateRecordName`'s doc describes the old record

**Location:** `internal/lymdirs/dirs.go:229`

**Issue:** The doc says the record keeps "the build it last refused, with the cause", but the record now keeps a bounded list of refused builds.

### [LOW] The blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md:70`

**Issue:** The summary's own Merge danger text says a per-farm entry fails an older build's config load.
That load is `gateslot.LoadConfig`, which every gate run makes, so the break reaches the whole gate on such a machine, not only the farm.

## Rejected

- No test pins that `placed` carries `view.machine` into `farmTierRun` (lens code-tests, LOW): a single wiring case that loses no data and corrupts no record, which the rubric counts as no finding.
- No test covers `--set farm.tier_parallel.<farm machine>.tier1=8` through the new open-map shape (lens code-tests, LOW): a single case of the same kind; the shape walk was traced correct by the correctness lens.
- The retry row's expected wait is the `updateRetryAfter` constant (lens code-tests, NIT): the row pins that this path waits the retry span rather than the swap bound, which the constant states; it is not a tautology of the code's computation.
- Remaining "start the farm again from its shortcut" texts in `serve.go`, `provision.go` and `scheduler.go`: start, provision and root refusals, not update refusals, so outside the entry's first goal.
- An old update record's `refused`/`cause` keys are ignored after the upgrade: the change description names it, and the forgotten build is refused again by its probe at its next update.
