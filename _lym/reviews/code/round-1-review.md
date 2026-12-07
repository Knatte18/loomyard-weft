---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/gatecli/redfirstcheckout.go#buildInWorktree
    summary: The red-first build in the worktree runs the hub's gate.build without holding any internal/gateslot slot, which PATTERN-gate-slot forbids for every gate build or test.
    fix: "Make the worktree build hold one gate slot. Open the hub's pool as `lym gate test` does (`hubgeom.GateSlots(location)`, internal/gatecli/run.go:199), passing it from runRedFirst through redFirstDiff into checkoutRedFirstCall. Take one slot with `pool.Acquire(ctx, gateslot.Holder{Worktree: c.root, Site: ...})`, as internal/driftengine/steprun.go:300 and internal/cardverify/runner.go:199 do. Run the build under that lease, with its env passed through `gateslot.HolderEnv(env, lease, limits.Tier0Parallel)`, and release the lease when the build ends. Add the red-first worktree build to the non-tier holder list in internal/gateslot/doc.go:98-101, and delete the sentence \"It runs outside the gate's slots\" from buildInWorktree's doc comment. Unverified: which Site value and which source of Limits a non-tier holder in gatecli should use. Read acquireSlot in internal/gatecli/run.go:750 for the gatecli pattern before choosing."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/redfirstcheckout.go#buildInWorktree
    summary: The worktree build's environment is os.Environ() plus the build's env, not the gate's child environment, so it misses the hub env module's entries and keeps the strand name, trace id and prebuilt variables.
    fix: "In runRedFirst (internal/gatecli/redfirst.go), load the hub env with `envconfig.LoadConfig(configDirs(location, inHub))`, as runTest does at internal/gatecli/run.go:92. Carry it through redFirstDiff into checkoutRedFirstCall as a new field, and set it in checkoutCallOf. In buildInWorktree, set `cmd.Env = slices.Concat(gateEnv(os.Environ(), c.hubEnv), renderBuildEnv(step))` in place of `slices.Concat(os.Environ(), renderBuildEnv(step))`. With F1, wrap that slice in gateslot.HolderEnv."
  - id: F3
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: internal/gatecli/redfirstcheckout.go#ensurePackages
    summary: "The worktree build runs only when neither the worktree root nor any fitting tier's dir holds the package directory. D10 says it runs when the worktree root holds none."
    fix: "Two choices for the run's parent. Accept the root-or-tier-dir trigger: the change description's design decision argues that a root-only rule would rebuild and then fail on a Python hub whose .venv sits in the tier's dir. Or narrow holdsPackages in ensurePackages to the worktree root alone, and make docs/python-hub.md and docs/typescript-hub.md say the same. Leave the code as it stands until the parent rules."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/redfirstcheckout.go#buildInWorktree
    summary: "A build that times out, is cancelled, or whose shell cannot start reads as \"gate.build exited 1 in the worktree\". Its way forward says to read output the build never wrote."
    fix: "Bound the build with withTimeoutMin (internal/gatecli/tierrun.go:497), as runBuild does at internal/gatecli/build.go:49. Have buildInWorktree return the timeout and the not-started case beside the exit code: errors.Is(context.Cause(buildCtx), errTimeoutMinPassed) for a timeout, and cmd.Process == nil for a shell that did not start. In ensurePackages, word each refusal by its cause. Name gateslot.BuildTimeoutLine's timeout for the first. For the second, use the way forward runBuild gives at internal/gatecli/build.go:65."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/redfirstcheckout.go#run
    summary: "When a tier ran tests but none of their classnames matched a changed file and the tier exited non-zero, the reason reads \"exited N before any test ran\". That is false: vitest ran tests."
    fix: "In run's `case verdict.noTestRan:` branch, use the \"exited N before any test ran\" wording only when the run's JUnit file held no test case. When verdict.cause is set by the kind's judge, as judgeTypeScriptRedFirst does for a root mismatch, say \"the run of <tier> ran none of them\" with the exit code and the cause. One way is a checkoutVerdict field that judgeCheckoutRun sets on its zero-case branch."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gateslot/tiers.go#TiersValue
    summary: TiersValue returns none before it adds the language line, so a hub with a scoper set and no tiers declared renders no language line. The plan overview block then tells the writer to leave the key out, and the plan defaults to go.
    fix: "In TiersValue, add the `- language:` line before the `len(c.Tiers) == 0` return. A hub with a scoper set and no tiers then renders that line alone, and the value stays `none` only when the scoper is empty too. Extend the TiersValue case in internal/gateslot/config_test.go#TestConfig_TierUse with a row for a dotnet hub with no tiers, if a row of that table fits it. Unverified: whether gateTiersOrNone in internal/websterengine/render.go or the plan stencils read the literal `none` specially. Read them before changing the value's shape."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/redfirst.go#redFirstCmd
    summary: "The verb's Long help still says \"A test that does not build or import on the base counts as failing there.\" Under typescript-checkout, a test file that fails to load and that vitest records neither as a test case nor as a failing suite reads unjudged."
    fix: "In redFirstCmd's Long text, scope that sentence to the kinds it holds for, and add that under the typescript scoper such a file reads unjudged. For example: \"A test that does not build or import on the base counts as failing there, except a TypeScript test file that vitest records neither as a test case nor as a failing suite, which reads unjudged.\""
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/python-hub.md:147
    summary: ensurePackages now exits 1 when the worktree holds no .venv or node_modules and the hub declares no gate.build, but the docs name only a build that fails or makes no such directory.
    fix: "In docs/python-hub.md's Red-first section, docs/typescript-hub.md's Red-first section and the red-first paragraph of internal/gatecli/doc.go, add that a hub that declares no gate.build also fails the check with exit 1 when the worktree holds no .venv or node_modules, naming the build to declare."
---

### [BLOCKING] The red-first worktree build holds no gate slot

**Location:** `internal/gatecli/redfirstcheckout.go#buildInWorktree`

**Issue:** `buildInWorktree` runs `gate.build`, an `npm ci` and `tsc` or a virtual environment build, as a tied child with no `internal/gateslot` lease.
Its own doc comment says "It runs outside the gate's slots and records no run".
`pattern/PATTERN-gate-slot.md` says "A gate build or test runs only holding `internal/gateslot` slots, in one of the places below": a tier run, or one of the non-tier holders listed in `internal/gateslot/doc.go:98-101`.
This build is neither, so it runs beside the hub's other gate work without counting against the slot limit.
That breaks a listed constraint, which makes it BLOCKING.

### [MEDIUM] The worktree build runs without the gate's child environment

**Location:** `internal/gatecli/redfirstcheckout.go#buildInWorktree`

**Issue:** The build sets `cmd.Env = slices.Concat(os.Environ(), renderBuildEnv(step))`.
The gate's own build gets its env from `gateEnv(os.Environ(), hubEnv)` (`internal/gatecli/run.go:232`, `:979-986`).
That env strips the strand name, the trace id and the prebuilt `lym`, adds the hub env module's entries, and turns the build servers off.
A hub whose env module puts its `node` or `uv` on `PATH` can therefore pass `gate.build` in `lym gate test` and fail it, or build with another toolchain, under red-first.
The layering that `internal/envconfig/template.yaml:3` documents does not hold for this build.

### [LOW] The build trigger reads the root and every tier dir, where D10 names the root

**Location:** `internal/gatecli/redfirstcheckout.go#ensurePackages`

**Issue:** `holdsPackages` checks the worktree root and each fitting tier's `dir`.
D10 says the check builds "when the worktree root holds none".
The change description records this as the writer's own design decision, with a reason.
No added entry or ruling settles it, so the call is the parent's.

### [LOW] A timed-out or unstarted build is reported as a plain exit 1

**Location:** `internal/gatecli/redfirstcheckout.go#buildInWorktree`

**Issue:** `exitCodeOf` returns 1 for a killed or unstarted child.
`ensurePackages` then says "gate.build exited 1 in the worktree… read the build's output above".
`runBuild` tells a timeout and a shell that did not start apart from a failed build (`internal/gatecli/build.go:62-66`, `:82-90`); this path does not.
The timeout also counts wall time through `context.WithTimeout`, where `runBuild` counts awake time through `withTimeoutMin`.

### [LOW] A root-mismatch reason claims no test ran when tests ran

**Location:** `internal/gatecli/redfirstcheckout.go#run`

**Issue:** `judgeTypeScriptRedFirst` sets `noTestRan` when the run's test cases name no changed file.
That happens when vitest's root differs from the tier's `dir` and tests did run.
With a non-zero tier exit, `run` prefixes the reason with "exited N before any test ran", which contradicts the root-mismatch cause that follows it.

### [LOW] TiersValue drops the language line for a hub with no tiers

**Location:** `internal/gateslot/tiers.go#TiersValue`

**Issue:** `TiersValue` returns `none` when `len(c.Tiers) == 0`, before it adds the new `- language:` line.
The plan overview block (`contracts/stencils/loom/loom-block-plan-overview.md`) tells the writer to leave `language:` out when the lists hold no language line.
So a TypeScript or Python hub that has a scoper but no tiers yet writes plans that default to `go`.

### [LOW] The red-first help still says every test that fails to load counts as failing

**Location:** `internal/gatecli/redfirst.go#redFirstCmd`

**Issue:** The Long help keeps the line "A test that does not build or import on the base counts as failing there."
The diff edits the lines around it.
Under `typescript-checkout`, D10's stated bound makes a file that vitest records neither as a test case nor as a failing suite read unjudged.

### [LOW] The refusal for no declared build is undocumented

**Location:** `docs/python-hub.md:147`

**Issue:** `ensurePackages` refuses with exit 1 when the worktree holds no package directory and the hub declares no `gate.build`.
Before this change, a Python hub in that state still ran red-first.
`docs/python-hub.md`, `docs/typescript-hub.md` and `internal/gatecli/doc.go` name only a build that fails or makes no such directory.

## Rejected

- code-tests' LOW finding on `internal/gateslot/config_test.go:1247-1252`, the full-sentence assertion of the rendered language line. `TestConfig_TierUse` already compares the whole rendered `TiersValue` string, and that value is a contract the plan and webster prompts take verbatim. It is not static prose of a stencil, spec or doc, so the new row follows the test's existing convention.
