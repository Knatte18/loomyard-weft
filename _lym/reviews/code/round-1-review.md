---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: internal/preflightshed/preflight.go:100
    summary: "The Preflight way forward renders webster.batch_profile and weaver.batch_profile from the module literals \"webster\" and \"weaver\", breaking PATTERN-config-key-names (named constants) and PATTERN-code-conventions (one named constant, never a repeated literal)."
    fix: "In internal/batcher/keynames.go add an exported func ChoiceKeyNames() []string that returns configengine.KeyName(websterModule, ChoiceKey) and configengine.KeyName(weaverModule, ChoiceKey). Use it in activeInstead (internal/batcher/config.go) and in batchifierWayForward (internal/preflightshed/preflight.go:100-102), which already imports internal/batcher, so no literal module name is left in preflightshed. Keep batcher's websterModule and weaverModule constants: websterengine/config.go imports internal/batcher, so batcher cannot reach the engines' own configModule constants."
  - id: F2
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/loomcli/wiring.go:691
    summary: "The wire-time batcher.Named on webster.batch_profile returns its error bare, with no way-forward clause, so a webster.batch_profile naming no profile refuses every fully wired loom verb, a Weaver run included, against PATTERN-refusal-way-forward (every refusal reachable through a loom verb names its way forward)."
    fix: "At internal/loomcli/wiring.go:691-694, when errors.Is(err, batcher.ErrRetiredKey), return fmt.Errorf(\"%w, then re-run the verb\", err), since that error already ends in its own way forward. Otherwise return fmt.Errorf(\"%w; way forward: fix %s or the batcher.yaml profile it names, then re-run the verb\", err, websterengine.BatchProfileKeyName()). Add a row to internal/loomcli/wiring_test.go that seeds webster.yaml with batch_profile: nope and asserts the wire error contains \"webster.batch_profile\" and \"way forward:\". Unverified: which seeding helper TestWire_DefaultConfig's fixture offers for webster.yaml. If it has none, seed the file through hubforge.SeedConfig as internal/webstercli/verbs_test.go does."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/wiring.go:827
    summary: "The Preflight batcher closure loads weaver.yaml itself, so a weaver.yaml fault such as a bad ladder reaches batcherFailure and is reported as \"batchifier did not resolve\" with a batcher.yaml way forward, pointing the operator at the wrong file; it also mixes a wire-time webster snapshot with a call-time weaver read."
    fix: "Move weaverengine.LoadConfig(configDirs, \"weaver\") out of the closure into the `if holdsImplementer` block of internal/loomcli/wiring.go, before the closure is built. On error, return fmt.Errorf(\"%w; way forward: fix weaver.yaml with `lym config weaver`\", err), the text internal/shedrecipe/entries_weaver.go's weaverConfigWayForward uses. Capture weaverCfg.BatchProfile the way websterProfile is captured, so the closure only calls batcher.Named for the two profiles."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The Merge danger blast radius names only batcher, but the diff also changes the webster.yaml and weaver.yaml templates, moves every Weaver run onto a Haiku-led ladder, changes the loom Preflight check, and has the hub walk rewrite the board's batcher.yaml, which an older binary then reads with no active key and resolves to identity for Webster."
    fix: "In the summary's ## Merge danger section, widen the blast radius to batcher, webster, weaver, the loom Preflight row and the hub-wide reconcile (configreg/hubreconcile). Add one sentence that once a hub's walk removes batcher.active from the board, an older binary on that hub batches Webster with identity, one card per batch."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/configreg/configreg_test.go
    summary: "No test pins the batcher module's registration: dropping its RetireActive reinterpretation, or switching CheckLoad off LoadProfiles, fails no test, and the dropped reinterpretation would leave every upgraded hub whose base batcher.yaml sets active refusing every load."
    fix: "Add a test beside TestLookup_BeamCarriesThePullRequestModesReinterpretationAfterThePerTaskOne in internal/configreg/configreg_test.go (package configreg). It calls Lookup(\"batcher\") and asserts exactly one Reinterpretation, with ID batcher.RetiredActiveReinterpretationID and a non-nil Rewrite. It also runs module.CheckLoad over a t.TempDir() anchor whose _lym/config/batcher.yaml holds `profiles:` with `mine: {batchifier: bogus}`, and asserts an error marked configengine.ErrInvalid that contains \"bogus\"."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/loomcli/wiring.go:826
    summary: "No test reaches the Preflight closure's new paths: a weaver.batch_profile naming no profile, a webster.batch_profile naming no profile, and, after F3, a weaver.yaml that does not load. TestWire_DefaultConfig only checks the default config."
    fix: "In internal/loomcli/wiring_test.go, add table rows over the fixture TestWire_DefaultConfig uses for a recipe with an Implementer row. Seed webster.yaml or weaver.yaml with batch_profile: nope, call the wired PreflightBatcher, and assert its error contains \"webster.batch_profile\" or \"weaver.batch_profile\" respectively. Unverified: how that fixture exposes the shedrecipe Env's PreflightBatcher; if it does not, reach it through the field the wire hands shedrecipe."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-affected-set
    location: internal/webstercli/wiring.go:142
    summary: "When webster.batch_profile names no profile, webstercli's refusal (hub wiring line 142, standalone line 316) goes through configLoadError(\"batcher.yaml\", err), whose way forward says only \"fix batcher.yaml under _lym/config\", though the fault may sit in webster.yaml."
    fix: "At internal/webstercli/wiring.go:142 and :316, pass configLoadError the label \"batcher.yaml or webster.yaml's batch_profile\" so the ErrInvalid branch's way forward names both files. Update the expected substring in internal/webstercli/verbs_test.go's \"unknown batcher fails fast\" row to match."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/webstercli/validate.go:287
    summary: "Comments and help text still describe the retired single \"active batchifier\" or \"active profile\", among them the user-facing --batches flag help."
    fix: "Reword each to name the profile webster.batch_profile (or the implementer's batch profile) names, in place of the active batchifier or profile. The sites are internal/webstercli/validate.go:17, :166 and :287; internal/websterengine/partition.go:2, :44 and :47, rebaseline.go:200, runlevel.go:116 and :500, and doc.go:104; internal/loomcli/wiring.go:373; and internal/batcher/identity.go:10. In internal/batcher/doc.go:4 replace \"a standalone step webster consumes\" with \"a standalone step each implementer consumes\". In internal/preflightshed/doc.go, the check's description should say it resolves both implementers' batch profiles."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/configreg/runsettings_test.go
    summary: "The new run-settings refusal of batcher.active through RetiredWayForward has no row; the file's way-forward rows cover other modules only."
    fix: "Add a row shaped like the plan_max_bounces row (internal/configreg/runsettings_test.go:72) with run settings {\"batcher\": {\"active\": \"wide\"}}. Assert the refusal contains \"batcher.active\" and \"webster.batch_profile\", is marked configengine.ErrInvalid, and carries the way forward \"name each implementer's profile in its own config instead\"."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/loomshed/weaver_test.go
    summary: "The Weaver row's Stuck reason is checked only for its prefix, so resolving with webster's key name in place of weaver.batch_profile would pass; the Webster counterpart is pinned literally in gates_test.go."
    fix: "In TestWeaverProducer_Call/BrokenBatcherConfigIsStuckAndSpawnsNothing, also assert pointer.Reason contains the literal \"way forward: fix weaver.batch_profile or the batcher.yaml profile it names, then re-step\"."
  - id: F11
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/preflightshed/preflight_test.go:98
    summary: "The changed Preflight way-forward text is asserted only through the batchifierWayForward variable itself (lines 98 and 245), so the test is tautological and would pass whatever the text says."
    fix: "Replace batchifierWayForward in the expected reasons at internal/preflightshed/preflight_test.go:98 and :245 with the literal \"; way forward: fix batcher.yaml, or the implementer key (webster.batch_profile or weaver.batch_profile) whose profile the error names, then re-step\"."
  - id: F12
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/loomcli/wiring_test.go
    summary: "No test fails if the loom wiring or webstercli's standalone wiring ignores the configured webster.batch_profile, since an empty name still resolves identity and TestWire_DefaultConfig checks only that Batcher is non-nil."
    fix: "In TestWire_DefaultConfig (internal/loomcli/wiring_test.go), assert deps.Batcher.Name() == \"wide\", the webster template's batch_profile. Add the same assertion to a webstercli standalone test that drives wireStandalone. Unverified: which existing webstercli test drives the standalone path; if none does, add one row to TestPersistentPreRunE_BatcherSelection's standalone counterpart, or name the gap to the parent."
  - id: F13
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/batcher/config_test.go#TestNamed
    summary: "ConfigSpec's doc claims a local override file holding active reaches the load's retired-key refusal, but no row seeds a local file; TestNamed seeds only worktree and repo-default files."
    fix: "Add a TestNamed row that writes active: wide to configengine.LocalFile(baseDir, \"batcher\"), creating its directory, over the template worktree file. Assert the error wraps batcher.ErrRetiredKey, names that local file, and contains \"webster.batch_profile\"."
  - id: F14
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/batcher/reinterpret.go:49
    summary: "RetireActive reports a non-scalar active value, a sequence or mapping, as which named \"\", so the notice drops the value the operator had set; no row covers it."
    fix: "In RetireActive, when root.Content[at+1].Kind is not yaml.ScalarNode, word the line as \"removed batcher.active, which held a non-scalar value\" in place of quoting .Value. Add a TestRetireActive row with input \"active: [a, b]\\nprofiles: {}\\n\" asserting the removal and that line."
  - id: F15
    severity: NIT
    class: consistency
    origin: lens:code-tests
    location: internal/webstercli/verbs_test.go
    summary: "The new TestPersistentPreRunE_BatcherSelection row for a batcher.yaml still setting active repeats coverage the \"a batcher profile carrying master_base\" row already gives configLoadError's ErrRetiredKey branch; TestNamed/retiredActiveIsRefusedNamingTheImplementerKeys already pins the active-specific text."
    fix: "Remove the \"a batcher.yaml still setting the retired active key\" row from TestPersistentPreRunE_BatcherSelection in internal/webstercli/verbs_test.go."
---

### [BLOCKING] Preflight way forward renders key names from module literals

**Location:** `internal/preflightshed/preflight.go:100`

**Issue:** `batchifierWayForward` builds `configengine.KeyName("webster", batcher.ChoiceKey)` and `configengine.KeyName("weaver", batcher.ChoiceKey)` from string literals.
`PATTERN-config-key-names` asks for rendering through the key-name helper from named constants, and `PATTERN-code-conventions` forbids a repeated literal for a name that can go stale.
`internal/batcher` already holds `websterModule` and `weaverModule` constants, and preflightshed already imports batcher, so the literals have a constant to use.
The batcher constants duplicate the engines' own `configModule` constants, but `websterengine` imports `batcher`, so the duplication is forced and is not raised.

### [BLOCKING] Wire-time profile resolution refuses with no way forward

**Location:** `internal/loomcli/wiring.go:691`

**Issue:** `wire()` resolves `webster.batch_profile` eagerly and returns `batcher.Named`'s error unchanged.
Outside the retired-key case that error carries no `way forward:` clause.
Every fully wired loom verb reaches it, and so does a run whose implementer is Weaver, which never uses Webster's profile.
The refusal therefore fires before the Webster row's Stuck reason or the Preflight reason could add the way forward they carry.
`PATTERN-refusal-way-forward` binds `internal/loom*`.
The diff changed this line and widened what causes the refusal to a key in `webster.yaml`, but left it without a way forward.

### [MEDIUM] Preflight reports a weaver.yaml fault as a batchifier fault

**Location:** `internal/loomcli/wiring.go:827`

**Issue:** The closure returns `weaverengine.LoadConfig`'s error.
`batcherFailure` (`internal/preflightshed/preflight.go:150-155`) prefixes that error with "batchifier did not resolve" and appends the batcher.yaml and implementer-key way forward.
A bad `weaver.ladder`, for example, then points the operator at batcher.yaml.
The closure also reads `weaver.yaml` when it is called, but uses a `webster.yaml` value captured at wire time.

### [MEDIUM] Merge danger blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md`

**Issue:** The blast radius reads only "batcher".
The diff changes both implementer templates and every Weaver run's model ladder.
It also changes loom's Preflight check and has the hub-wide walk rewrite the board's `batcher.yaml`.
After that rewrite, an older binary on the same hub reads no `active` key and batches Webster with identity.
The one-way door call stands.

### [MEDIUM] The batcher module's registration is unpinned

**Location:** `internal/configreg/configreg_test.go`

**Issue:** `RetireActive` and `RetiredActiveReinterpretationID` appear only in `internal/batcher/reinterpret_test.go`.
Dropping the reinterpretation from `configreg.Modules`, or pointing `CheckLoad` back at a single-profile loader, fails no test.
The beam module has a registration test of this kind; batcher has none.

### [MEDIUM] Preflight closure's new paths are untested

**Location:** `internal/loomcli/wiring.go:826`

**Issue:** The closure now resolves both implementers' profiles and loads `weaver.yaml`.
No test drives a bad `weaver.batch_profile`, a bad `webster.batch_profile`, or a `weaver.yaml` that fails to load through it.

### [LOW] webstercli way forward names only batcher.yaml for a bad batch_profile

**Location:** `internal/webstercli/wiring.go:142`

**Issue:** The error text names `webster.batch_profile`, but the way forward the `ErrInvalid` branch adds is "fix batcher.yaml under _lym/config".
The standalone wiring at line 316 does the same.

### [LOW] Leftover wording of the single active batchifier

**Location:** `internal/webstercli/validate.go:287`

**Issue:** Several comments still describe one "active batchifier", and so does the `--batches` flag help.
`batcher/doc.go:4` says only webster consumes the step, and preflightshed's doc describes the check as loading batcher.yaml alone.
Focus item 5 asked for these to go.

### [LOW] Run-settings refusal of batcher.active has no row

**Location:** `internal/configreg/runsettings_test.go`

**Issue:** `RetiredWayForward` gains the `active` entry, and `refuseRetiredKeys` reads it, but no row reaches the batcher case.

### [LOW] Weaver Stuck reason's chooser is unpinned

**Location:** `internal/loomshed/weaver_test.go`

**Issue:** The broken-config row checks only the reason's prefix, so the key the reason names is unchecked.

### [LOW] Preflight way-forward assertion is tautological

**Location:** `internal/preflightshed/preflight_test.go:98`

**Issue:** The expected reason is built from the same variable the code uses, so a wrong text passes.

### [LOW] Default profile resolution is unpinned at the wiring sites

**Location:** `internal/loomcli/wiring_test.go`

**Issue:** An empty profile name resolves identity without error.
If a wiring site dropped `websterCfg.BatchProfile`, the existing non-nil check would still pass.

### [LOW] Local-layer retired active refusal is unpinned

**Location:** `internal/batcher/config_test.go#TestNamed`

**Issue:** `ConfigSpec` admits `active` in the local layer as `CategoryNone` so that the load refuses it with the implementer keys.
No row seeds a local file to show that.

### [NIT] Non-scalar active value reported as empty

**Location:** `internal/batcher/reinterpret.go:49`

**Issue:** `.Value` of a sequence or mapping node is empty, so the orch notice reads `which named ""`.

### [NIT] Redundant webstercli retired-active row

**Location:** `internal/webstercli/verbs_test.go`

**Issue:** The `ErrRetiredKey` mapping in `configLoadError` is already covered by the master_base row.
The `active` refusal text is already covered in `internal/batcher`.

## Rejected

- code-scope's LOW scope finding, that `LoadProfiles` as `CheckLoad` is unrequested: retiring `active` forces a replacement for the module check, since no profile name is left to resolve, and building every profile is the direct counterpart. `newLoadFailure` refuses a write only when it adds a new load error. The code-tests finding on the same `CheckLoad` is folded into F5.

## Focus departures

- "Weaver's new ladder (internal/weaverengine/template.yaml): does haiku[medium] resolve and launch through the shipped model registry and engine…": the alias resolves through `internal/modelspec` (registry and template), and the Claude engine passes an explicit effort through `effortFor` with no per-model refusal (`internal/shuttleengine/claudeengine/subagents.go:16-21`). No live launch on Haiku was run, because this step is read-only and spawns no agent. No code, test or doc outside the research reports depends on the former rungs.
