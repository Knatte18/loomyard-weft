---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/gatecli/test_integration_test.go#TestGateTest_LiveFlowsOverOneHub
    summary: Live-rig checks whose decisions never moved to gatecore were removed with no covering test and no Loosened-Check trailer.
    fix: "Restore each dropped live check as a step of its file's kept shared-rig flow. (1) The prebuilt lym export from base test_integration_test.go:1458-1520 (TestGateTest_SingleTierRunsUnderItsEnvFlagsAndPrebuild) goes into TestGateTest_LiveFlowsOverOneHub. It covers three things: a tier without prebuilt_lym sees no inherited gateslot.PrebuiltLymEnv; tier3 sees a lym- entry under f.pool.PrebuiltDir(); and a source change exports a new entry. (2) The hub env module layering step at base test_integration_test.go:1444 goes into the same flow. (3) The plan-edited-between-front-and-runner step from base detachfront_integration_test.go:761-774 goes into TestGateTest_DetachedRun_FrontLifeCycle as a rig.step. (4) The dotnet inert-only and empty-diff build steps from base scopes_integration_test.go:607 and :621 go into TestGateTest_DotnetBuildStep. For any step another package's test already holds on the same behaviour and no looser, name that test in the change description instead of restoring the step. gaterun's TestRunAttempt row PrebuildCarriesTheBuildFlags covers only the export to a command, not gatecli's per-tier opt-in, the stale-value drop or the store directory. Unverified: that each restored step fails once the code it covers is broken."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/detachfront.go#endStrayLine
    summary: endStrayLine now reads the process record and line file of every superseded run, test verb included, so a mid-write process file can cost up to five 20 ms retries under the key lock.
    fix: "In endStrayLine, read the process record and the line file only when the request was read and its Verb is gatecore.VerbCardVerify: guard the existing `if facts.RequestRead {` block with `facts.RequestRead && facts.Verb == verbCardVerify`. gatecore.EndsStrayLine stays as it is."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/gatecore/status_test.go:15
    summary: TestStatusHeld, TestStatusWaits and TestStatusEnvelopes are three narrow tests of one lym gate status rendering that one table test could hold.
    fix: "Merge TestStatusHeld, TestStatusWaits and TestStatusEnvelopes in internal/gatecore/status_test.go into one table-driven TestStatus. Each current case becomes a row whose func builds the rendered value with StatusHeld, StatusWaits, StatusOutsideHub or StatusInHub, and each row's expected literal stays as it is."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/gatecore/detach_test.go:295
    summary: TestPhaseText is a per-helper test whose phase texts TestDecideGoing already pins through the going answer's Phase.
    fix: "Delete TestPhaseText from internal/gatecore/detach_test.go. Move its two rows that TestDecideGoing lacks (state plus tier plus line, and all empty) into TestDecideGoing as rows asserting Going.Phase."
---

### [MEDIUM] Live checks dropped with no covering test

**Location:** `internal/gatecli/test_integration_test.go#TestGateTest_LiveFlowsOverOneHub`, together with `detachfront_integration_test.go` and `scopes_integration_test.go`

**Issue:** The goal asks to move the decisions into I/O-free code and to keep broad tests for what only a live rig shows.
These four checks are live-rig checks whose decisions stay outside `internal/gatecore`, so the goal does not cover dropping them:
- the prebuilt `lym` export;
- the hub env module's layering;
- a plan edited between the front's read and the runner's;
- the dotnet inert-only and empty-diff build steps.

The change description admits they have no tier0 row.
No commit in the range carries a `Loosened-Check:` trailer.
The base lines are named in the fix.

### [LOW] endStrayLine reads more than it used to for a test-verb run

**Location:** `internal/gatecli/detachfront.go#endStrayLine`

**Issue:** The base returned before any read once the verb was not `card-verify`.
The new code reads the process record (`detachrun.go:205`, which retries up to five times 20 ms apart) and the line file for every superseded run.
That contradicts the change description's claim that each decision's reads stay as lazy as before.

### [LOW] Three narrow status tests

**Location:** `internal/gatecore/status_test.go:15`

**Issue:** Three top-level tests with two or three rows each check one rendering, where the repository keeps one broad table test.

### [LOW] TestPhaseText duplicates TestDecideGoing

**Location:** `internal/gatecore/detach_test.go:295`

**Issue:** The phase texts it pins already reach `TestDecideGoing` through `Going.Phase`.

## Rejected

- Naming the task slug `ts-gatecli-nonfarm` in `docs/research/README.md` and the study preamble: the repository's research index already cites task slugs this way as its own subject, so this is no tooling-name finding.
- The speed figures lacking a sign that the command reached the changed path: the stated command runs `./internal/gatecli` with `-v`, and the description sums per top-level test from that output, which names the tests that ran the changed code.

Focus outcomes, each driven:
- **Cut live tests:** their decisions are covered by gatecore rows or kept flows, apart from F1.
- **gatecore:** imports only the standard library and does no I/O. The callers keep their refusal texts and exit classification, which the code-correctness lens checked case by case.
- **Corrupt-token loop:** present at base `farm_integration_linux_test.go:250-254` and unchanged, so no restore was needed.
- **Timings:** the change description carries two runs per tier of the stated command against the base.
- **Test economy:** F3 and F4; no tautological rows were found.
- **PATTERN-leaf-packages:** it names no tooling, and the directive declares no PATTERN change.
