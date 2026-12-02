---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    location: internal/shuttleparity/seats_test.go#gateLayerRefusing
    summary: The new parity-fixture gate layer is built by string-editing gateslot.ConfigTemplate(), a new hand-edited stand-in for another module's config that PATTERN-test-stand-ins forbids
    fix: "In internal/shuttleparity/seats_test.go delete gateLayerRefusing. In newParityFixture's files map write configengine.ConfigFile(board, \"gate\") as gateslot.ConfigTemplate() unchanged, as the darn, landing and drift layers are written. After the files are written, set the refuse list through the gate module's own writer: configengine.Set(configengine.Dirs{Anchor: anchor, Board: board}, gateslot.ConfigSpec(), configengine.LayerDefault, []yamlengine.KV{{Key: \"refuse_raw\", Value: \"[\" + fixtureRefuseRaw + \"]\"}}), failing the test on its error; add the internal/yamlengine import. internal/beamcli/dobbydeps_integration_test.go:122 shows the same call with gateslot.ConfigSpec() and LayerDefault. Unverified: that Set accepts a YAML flow list as the Value of a list key, and that LayerDefault resolves to the board's gate.yaml for these Dirs (configengine/set.go layerPath picks dirs.Board for LayerDefault). The test must still fail once the refuse row is dropped from either engine; that is unverified after the change."
    origin: lens:code-affected-set
  - id: F2
    severity: BLOCKING
    class: design
    location: internal/shuttlecli/manifest_test.go#TestManifestEngines_CodexPrepareRunsNoHookOrProbe
    summary: The new test hand-writes the codex.yaml base and local layers and the claude.yaml layer as YAML literals, new stand-ins for codexengine's and claudeengine's config that PATTERN-test-stand-ins forbids
    fix: "In TestManifestEngines_CodexPrepareRunsNoHookOrProbe drop the three configengine.ConfigFile/LocalFile entries from the files map and write those settings through configengine.Set over each module's spec instead: codexengine.ConfigSpec() with sandbox_mode=auto and writable_roots=[], its local layer with home and operator_home, and claudeengine.ConfigSpec() with session_scope.enabled=false, each failing the test on its error. internal/shuttleengine/claudeengine/config_test.go:254 shows a Set call over an engine's ConfigSpec(). Unverified: which configengine.Layer writes ConfigFile(anchor, ...) and LocalFile(anchor, ...) for Dirs{Anchor: anchor} with no Board, and that a standalone base layer is scaffolded from the template there as configengine.Set's doc says; read layerPath in internal/configengine/set.go to pick the layers."
    origin: lens:code-affected-set
  - id: F3
    severity: LOW
    class: design
    location: internal/shuttleparity/seats_test.go#refuseRawRowNames
    summary: The expected refuse-row names are derived from shellguard.Rows, so if that table stops adding a row for a non-empty list the loop checks nothing and the F5 pin passes vacuously
    fix: "In TestSeats_CodexManifestHoldsClaudes, before the loop over refuseRawRowNames(), call t.Fatalf when it returns no names, saying shellguard adds no row for the fixture's gate.refuse_raw prefix and the refuse-row pin checks nothing. Unverified: that the test still fails once the refuse row is dropped from Claude's manifest."
    origin: lens:code-tests
  - id: F4
    severity: LOW
    class: design
    location: internal/shuttlecli/manifest_test.go#TestManifestEngines_CodexPrepareRunsNoHookOrProbe
    summary: "The test's doc says neither the hook nor the probe ran, but a real probe that finds Codex's sandbox working also settles auto to workspace-write, so the sandbox assertion does not tell the seam from a real probe"
    fix: "Make the real probe's result differ from the seam's: before manifestEngines, t.Setenv(\"PATH\", t.TempDir()) so a real probe cannot start codex and auto settles to danger-full-access, which the sandbox-mode assertion then rejects. Unverified: that the real probe in internal/shuttleengine/codexengine/sandbox.go resolves codex through PATH and that a failed probe under auto settles to danger-full-access; the handler did not read that file. If either does not hold, narrow the doc comment's last claim to the hook alone, since the hook item's ErrHookUnrun reason is what proves the seams are wired."
    origin: lens:code-tests
---

Reviewed `git diff 40c57f3e1a6edc89b93ac53e7d24f7af85ca7b28..HEAD` against the decision record's board entry.
Every goal point has a change that builds it, and no change goes beyond them.
F1's shared keys, F4's single way-forward constant, F7's `manifestEngines`, F9's kept passages with a logged failure, and the F8, F13, F14 and F15 test rows each do what the entry asks.
The blocking findings are two new test fixtures that hand-write another module's config, against `PATTERN-test-stand-ins`.
No build or test was run by the handler; the verify gate owns that.

### [BLOCKING] Parity fixture string-edits the gate config template

**Location:** `internal/shuttleparity/seats_test.go#gateLayerRefusing`
**Issue:** `pattern/PATTERN-test-stand-ins.md` says a config file is written by `configengine.Set` over that module's template, and the test edits no byte of either; it also says no change adds such a stand-in.
`gateLayerRefusing` replaces the `refuse_raw: []` line of `gateslot.ConfigTemplate()` by `strings.Replace`.

### [BLOCKING] Verb wiring test hand-writes engine config layers

**Location:** `internal/shuttlecli/manifest_test.go#TestManifestEngines_CodexPrepareRunsNoHookOrProbe`
**Issue:** The test writes `codex.yaml`, the Codex local layer and `claude.yaml` as literals.
They mirror `internal/shuttleengines/codexlaunch_test.go`, but that fixture predates the rule and is no licence for a new one.

### [LOW] Refuse-row pin can pass with nothing to check

**Location:** `internal/shuttleparity/seats_test.go#refuseRawRowNames`
**Issue:** `refuseRawRowNames` diffs `shellguard.Rows` with and without the prefix.
An empty result makes the loop in `TestSeats_CodexManifestHoldsClaudes` assert nothing, while the test's doc says it fails when no Claude manifest holds the refuse row.

### [LOW] Verb wiring test does not prove the sandbox probe stayed unrun

**Location:** `internal/shuttlecli/manifest_test.go#TestManifestEngines_CodexPrepareRunsNoHookOrProbe`
**Issue:** `ConfiguredSandbox` and a successful real probe both settle `auto` to `workspace-write`.
The hook half of the test does pin the seams, since only `UnrunHooks` yields the `ErrHookUnrun` reason, so `shuttleengines.New` still fails it.

## Rejected

- Test files still spell the shared keys as literals (`claudeengine/manifest_test.go`, `codexengine/manifest_test.go`, `run_test.go`): expected values taken from literals is the testing rule, not a second declaration.
- Commit 7e5387c2a moving the fixture's Claude directory to `base/.claude`: a default-account launch unsets `CLAUDE_CONFIG_DIR` (`claudeengine/accountenv.go` `accountLaunch`), so the move is what makes Claude's manifests hold the plugin and skill channels F13's check needs; it loosens no assertion.
- `readHeddleStanding` passing the file-entry error on is untested beyond the pure function: both heddle reads share one lock and file, so a real store cannot fail only the second, and the change is one line.
- Merge danger `two-way` with blast radius `shuttle`: the diff changes no record format, config meaning or outward push.
