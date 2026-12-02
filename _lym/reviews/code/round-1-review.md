---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: internal/configreg/configreg_test.go:291
    summary: "Classifying `farm.tier_parallel` as a machine key leaves `TestModules_EveryTemplateKeyClassified/gate` failing at tier0, since its `wantMachineKeys` for gate still lacks the key."
    fix: "In `internal/configreg/configreg_test.go`, in the `if m.Name == \"gate\"` branch, change `wantMachineKeys = []string{\"farm.listen\", \"slots\", \"tier_parallel\"}` to `wantMachineKeys = []string{\"farm.listen\", \"farm.tier_parallel\", \"slots\", \"tier_parallel\"}`, the sorted order `configengine.MachineKeys` returns."
  - id: F2
    severity: BLOCKING
    class: design
    origin: handler
    location: "internal/gatecli/farmchoice_test.go#TestFarmAfterRedial"
    summary: "TestFarmAfterRedial hand-writes the farm listener's state record with `state.WriteJSON`, a stand-in for farmlisten's record that PATTERN-test-stand-ins forbids a test of another module to add."
    fix: "Rewrite `TestFarmAfterRedial` in `internal/gatecli/farmchoice_test.go` to drive `farmAfterRedial` through a scripted `farmLeaser` of the test file, passed as the `leaser` argument (or set on `execution.farmLeaser`). Its `Farm()` returns `fmt.Errorf(\"the connection to the farm on septim was lost: %w\", errFarmRedialing)` until the goroutine has read the wait line from `lineSignal`, then `farmView{machine: \"septim\"}, nil`. The past-the-grace row's leaser returns `errors.New(\"no farm is connected to the farm listener\")` at once, and the row keeps `wantWaited` false and the error text. `farmLeaser` is gatecli's own interface and production fills it with gatecli's own `listenerLeaser`, so the scripted leaser is no stand-in. Drop the `lymtemp` directory, `farmkit.StartOnFreePort`, `farmlisten.ReadState`, both `state.WriteJSON` calls and the imports only they used (`lymcwd`, `lymtemp`, `state`, `farmkit`, and `farmlisten` if no other use remains). `State.Redialing` inside and past the grace stays pinned by farmlisten's own `TestRun` subtest. Unverified: that the rewritten test still fails when `farmAfterRedial` stops waiting on `errFarmRedialing`, which the fixer checks by breaking the loop condition once."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/farmserve/serve.go:148
    summary: "The farm's TCP dial timeout is `farmwire.DefaultTiming().Silence`, so the one-minute silence bound also makes a black-holed candidate hold each redial pass for 60 s, past the 30 s `farmlisten.RedialGrace` the gate call waits."
    fix: "In `internal/farmserve/serve.go`, declare a named constant such as `// dialTimeout bounds one dial of a candidate, so an unreachable one holds a redial pass for no longer than the listener expects the redial to take.` `const dialTimeout = 15 * time.Second`, and replace `(&net.Dialer{Timeout: farmwire.DefaultTiming().Silence}).DialContext` with `(&net.Dialer{Timeout: dialTimeout}).DialContext`. Name the dial bound in the `farmserve` package doc beside the dial loop's backoff. The handshake bound in `internal/farmwire/conn.go:111` stays on `Silence`, since it bounds a peer that already answered."
  - id: F4
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/gateslot/config.go:76
    summary: "The board entry asks that a farm host carry its own per-tier settings beside its registration, but `gate.farm.tier_parallel` is one hub-side map keyed by tier alone, applied to whichever farm is held, with the override on the hub machine's layer."
    fix: "The run's parent chooses one of two. (a) Accept the hub-side map: the per-tier override lives in the hub's gate config and applies to whichever farm the hub holds, while the default comes from the farm's own Hello; the code stays as it is. (b) Key the per-tier counts to the farm: either the farm sends its per-tier counts in its Hello from a setting on the farm machine, or the hub's map gains the farm machine as a level (`gate.farm.tier_parallel.<farm machine>.<tier>`), and `farmTierRun` reads the entry of the farm `farmView.machine` names."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/gatecli/farmroute_integration_linux_test.go#TestRunFarmFallsBackAndRerunsLocally
    summary: "No test catches a break in placeTier's request-failure path, which waits out the redial of a farm lost while its request waited and asks again: the case the bug names, a call in the redial gap that falls back to this machine."
    fix: "Add a row to `TestRunFarmFallsBackAndRerunsLocally` in `internal/gatecli/farmroute_integration_linux_test.go`, or a `placeTier` test of its own, in which the farm's connection is lost while the tier's lease request waits and the farm dials again within `farmlisten.RedialGrace`. Assert that the tier runs on the farm and that no `runs on this machine, not the farm` line is printed. Unverified: which farmkit helper ends and redials the farm's connection in that test; the fixer reads the test's existing fallback rows and `internal/testkit/farmkit` for it."
  - id: F6
    severity: MEDIUM
    class: consistency
    origin: handler
    location: "_lym/landing/summary.md#Merge danger"
    summary: "The change description calls the door two-way while the diff changes formats other binaries read (the farm's Hello gains `threads`, the listener's state record gains `lost` and a farm's `threads`), and its blast radius `farm` names less than a refused `gate.farm.tier_parallel` entry can break: every gate call loads that config."
    fix: "In `_lym/landing/summary.md`, under `## Merge danger`, change the `**Door:**` line to `**Door:** one-way` and the `**Blast radius:**` line to `**Blast radius:** gate`."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: "internal/gatecli/farmchoice.go#placeTier"
    summary: "A farm request lost with its farm falls back to this machine when the farm has already dialled again by the time placeTier reads it, because the retry runs only when farmAfterRedial waited."
    fix: "In `internal/gatecli/farmroute.go`, give `farmView` a `since time.Time` field filled from `farm.Since` in `listenerLeaser.Farm`. In `internal/gatecli/farmchoice.go`, give `machineWait` a `started time.Time` set to `time.Now()` in `startWait`, and in `placeTier`'s grant case retry when `err == nil && (waited || refreshed.since.After(current.started))`, so a farm held again since the request was made gets the request once more. Take `current.started` before `e.removeWait(current)` releases it."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: "internal/gatecli/farmchoice.go#farmAfterRedial"
    summary: "farmAfterRedial ends only when the wall-clock `State.Redialing` turns false, so a clock stepped back after a loss keeps it waiting past the `RedialGrace` its own line promises, until the call is cancelled."
    fix: "In `farmAfterRedial`, take `deadline := time.Now().Add(farmlisten.RedialGrace)` before the loop, and end the loop once `time.Now()` is past it, returning the last read's view and error. The monotonic clock then bounds the wait, and a caller handed an error wrapping `errFarmRedialing` falls back as for any other farm error."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: "internal/gatecli/farmchoice.go#placeTier"
    summary: "While the farm redials, the kept weighing can move a run's local wait to the farm; the request fails at once with no farm held, and the run then waits out the redial holding no place in the local queue."
    fix: "In `placeTier`'s ticker case, keep `view` and `farmUp` on an error wrapping `errFarmRedialing` only while `current.machine == gateslot.MachineFarm`. When the current wait is local, set `farmUp = false`, so the chooser keeps the run where it waits. Update the `placeTier` doc line `A farm whose redial is awaited keeps its last weighing meanwhile.` to say it does so for a wait on the farm."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: "internal/gateslot/config.go#decodeFarmTierParallel"
    summary: "A `gate.farm.tier_parallel` entry for a tier the hub does not declare loads with no word and has no effect, where a `gate.tier_parallel` entry for one is dropped with a warning naming the way to remove it."
    fix: "Pass the decoded `tiers` and `machineLayerApplies` to `decodeFarmTierParallel` from `decodeConfig`. For an entry whose name `tiers` lacks, log a `logger.Warn` naming `keyName(FarmTierParallelKey)`, the tier and a way forward, and drop the entry. Give `undeclaredTierParallelWayForward` in `internal/gateslot/tiers.go` the key path as a parameter, so both maps name their own key. Add a `TestLoadConfig` row with an undeclared tier that loads with the entry dropped."
---

### [BLOCKING] The configreg classification test fails on the new machine key

**Location:** `internal/configreg/configreg_test.go:291`

**Issue:** `internal/gateslot/config.go:252` adds `FarmTierParallelKey: configengine.CategoryMachine`, so `configengine.MachineKeys` for gate returns `[farm.listen farm.tier_parallel slots tier_parallel]`.
The test still wants `[farm.listen slots tier_parallel]`.
`lym gate test ./internal/configreg`, run in this review, fails `TestModules_EveryTemplateKeyClassified/gate` at `configreg_test.go:309` with exactly that mismatch.
The rubric leaves a failing test to the verify gate, but the gate let this tree through without that package, so the failure is recorded here.

### [BLOCKING] TestFarmAfterRedial hand-writes the listener's state record

**Location:** `internal/gatecli/farmchoice_test.go#TestFarmAfterRedial`

**Issue:** The test reads farmlisten's record, sets `Lost` with a backdated time and later sets `Farms` and clears `Lost`, writing each with `state.WriteJSON` from `internal/gatecli`.
PATTERN-test-stand-ins: "A test never hand-writes another module's state, records, config or output", and "No change adds a stand-in this rule forbids."
The backdated `Lost.At` also stands in for an injectable grace.
`farmLeaser` is gatecli's own seam, which production fills with gatecli's own `listenerLeaser`, so a scripted leaser tests `farmAfterRedial` without a stand-in.
The `farm_test.go` status test's record write predates this diff and is not this finding's subject.

### [MEDIUM] The longer silence bound also lengthens the farm's dial timeout past the redial grace

**Location:** `internal/farmserve/serve.go:148`

**Issue:** `Run` defaults `opts.Dial` to `(&net.Dialer{Timeout: farmwire.DefaultTiming().Silence}).DialContext`, so the change to `DefaultTiming` raises each candidate's dial timeout from 15 s to 60 s.
`dialer.pass` in `internal/farmserve/dial.go` dials the candidates one after another.
An unreachable candidate ahead of the live one now holds the redial for up to a minute.
`farmAfterRedial` gives up after `farmlisten.RedialGrace`, 30 s, and the call falls back to this machine, the outcome the task removes.
Neither the commit messages, the change description nor the `farmserve` doc names the dial-timeout change.

### [MEDIUM] The hub-side per-tier map does not sit with the farm host

**Location:** `internal/gateslot/config.go:76`

**Issue:** The board entry's idea reads: "A farm host carries its own parallel settings for each tier, `-p` and `GOMAXPROCS`, beside its registration, defaulting to its thread count."
The default does come from the farm, through its Hello.
The per-tier override is `FarmConfig.TierParallel`, keyed only by tier name in the hub's gate config, and its machine override is the hub machine's layer.
`farmTierRun` looks it up by `tierName(run.number)` alone (`internal/gatecli/farmattempt.go:173`), so a farm of another size paired later inherits the counts.
The change description does not name this as a correction, and the record holds no added entry for it, so the call is the parent's.

### [MEDIUM] No test covers the retry of a farm request lost in the redial gap

**Location:** `internal/gatecli/farmroute_integration_linux_test.go#TestRunFarmFallsBackAndRerunsLocally`

**Issue:** `TestFarmAfterRedial` calls only `farmAfterRedial`.
The grant case in `placeTier` (`internal/gatecli/farmchoice.go:110-116`) has no test: there a failed farm request waits out the redial and asks again.
That path is the bug the entry reports, a call in the redial gap falling back to this machine.
So it is a behaviour that broke before, with nothing to catch a regression.

### [MEDIUM] The merge-danger call understates the change

**Location:** `_lym/landing/summary.md#Merge danger`

**Issue:** The section reads `**Door:** two-way` and `**Blast radius:** farm`.
The diff changes formats other binaries read: `farmwire.Hello` gains `threads`, read by listeners of other builds; the listener's state record gains `lost` and the farm's `threads`, read by gate calls of other builds.
The rubric makes a two-way call on such a change a finding.
`decodeConfig` now refuses a bad `gate.farm.tier_parallel` entry on every gate config load, local gate calls included, so the blast radius reaches the gate as a whole.

### [LOW] A farm already redialled when the lost request is handled gets no retry

**Location:** `internal/gatecli/farmchoice.go#placeTier`

**Issue:** The retry runs only when `farmAfterRedial` reports `waited`, and it waits only when it first reads the farm as redialing.
The farm's redial floor counts from the previous dial's start (`internal/farmserve/dial.go` `loop`), so a farm that held its connection for more than a second dials again at once.
When the farm is already held by the time `placeTier` reads the record, `waited` is false and the run falls back with the lost lease's cause while the farm is up.

### [LOW] The redial wait trusts the wall clock

**Location:** `internal/gatecli/farmchoice.go#farmAfterRedial`

**Issue:** `State.Redialing` compares `time.Now()` with the recorded `Lost.At`, and a JSON record carries no monotonic reading.
A clock stepped back after the loss keeps `now.Sub(At)` under the grace, so the loop outlasts the `waits up to 30s` line it printed and only cancellation ends it.

### [LOW] A local wait can move to a farm that is not connected

**Location:** `internal/gatecli/farmchoice.go#placeTier`

**Issue:** On an error wrapping `errFarmRedialing` the ticker case keeps `view` and `farmUp`, whichever machine the run waits on.
The chooser can then move a local wait to the farm: `endWait` cancels the local acquire, `newRelay` refuses the request at once with no farm held, and the run waits out the redial holding no place in the local queue.

### [LOW] Farm tier entries for undeclared tiers load silently

**Location:** `internal/gateslot/config.go#decodeFarmTierParallel`

**Issue:** `applyTierParallel` in `internal/gateslot/tiers.go` drops a `gate.tier_parallel` entry for an undeclared tier with a warning and a way forward.
`decodeFarmTierParallel` keeps such an entry with no word, so a typo such as `tierl` takes no effect and nothing says so.

## Rejected

- code-scope's LOW finding that a `gate.farm.tier_parallel` entry leaves `GOMAXPROCS` at Go's default for a tier whose env sets none: the docs, the template comment and commit `9a1568aa7` describe this, and such a tier runs with Go's default locally too, so its farm run matches its local one.
- code-correctness's MEDIUM finding on the dial and handshake bounds: merged into F3.
- A `GOMAXPROCS` literal as a hard-coded language choice under PATTERN-code-conventions: `goMaxProcsEnv` is one named constant, and the farm route only takes tiers counted with `go-json` (`farmRoute`), so the code branches on no language literal.
- The one-minute silence bound delaying detection of a dead farm: the entry asks for a longer bound, and the redial grace and the gate call's fallback bound the cost.
