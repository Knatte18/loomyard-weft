---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/gatecli/farmroute.go#rerunAfterFarm
    summary: No test catches a break in the build that rerunAfterFarm now runs before the local rerun of a shared_build tier, so a rerun that skipped it would pass on stale build output.
    fix: "In the integration test of internal/gatecli that drives a farm attempt into its local rerun and asserts records[1].Rerun (farmroute_integration_linux_test.go, per the code-tests lens; its table shape is unverified), add a row whose tier sets shared_build with a gate.build command that writes a marker file, and assert that a run record with build set precedes the rerun record. Add a second row whose build exits non-zero and assert the tier's record is blocked (blocked_by names the build log). Unverified: that the test still fails once the build call in rerunAfterFarm is removed."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:56
    summary: "The Merge danger door reads two-way, but the diff changes the run request wire format that the separate lymfarm binary reads (TierCommand gains env, ProtocolVersion 7 to 8)."
    fix: "In _lym/landing/summary.md's ## Merge danger section, change the line to exactly **Door:** one-way, and keep **Blast radius:** farm."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: handler
    location: internal/gatecli/farmroute.go#farmBuild
    summary: "The board entry asks to build once on the farm host, but each shared_build farm run, and each budget re-run on the farm, runs the whole build again, so a call that sends two such tiers builds twice there."
    fix: "Two choices for the run's parent: accept a build per farm run, as the change description and docs/dotnet-hub.md state (no code change); or build what is missing, a build kept on the farm across the runs of one call so the build runs once there."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmattempt.go#farmRunRequest
    summary: "A farm build runs with the tier's own env and test-cache GOFLAGS (the run's sent env), while a local build gets only the slot env and the build's env, so a tier env that changes the build builds differently on the farm."
    fix: "In farmRunRequest, give the build's TierCommand.Env, after the build's own entries, each name of renderTierEnv(run.tier) and GOFLAGS with its value from env (the call env before the tier's), so the build sees the env a local build sees. A name the call env lacks cannot be unset through replaceEnv; name that gap in the doc comment of farmRunRequest and in internal/gatecli/doc.go's farm paragraph. Alternatively, document the difference in both places."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmattempt.go#runFarmAttempt
    summary: "A farm build that times out reads as the tier outliving the summed bound, and a compiler crash with no failing test reads as a test-runner crash that judges no code; nothing names the build as the failed command."
    fix: "site not found — the farm result carries no index of the command that failed. Either add that index to farmwire.RunResult and have runFarmAttempt name the build in the timeout line and skip runnerCrash when the build was the command that ended the run, or state in internal/gatecli/doc.go's farm build paragraph that a farm build's timeout and crash read as the tier's."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-affected-set
    location: internal/gatecli/doc.go:268
    summary: "Placement history now compares a farm record whose wall holds the build with a local record whose wall does not (newRunHistory skips build records), and a farm with no history borrows the build-free local figure."
    fix: "Add a Bound line to the farm build paragraph of internal/gatecli/doc.go: a shared_build tier's farm records count the build in their wall, while its local records do not, so the machine choice weighs a farm run with its build against a local run without it."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gateslot/template.yaml:17
    summary: "The shared_build key's template text and pattern/PATTERN-gate-slot.md:25 still say the hub's build runs once per call, which a tier run sent to the farm no longer holds."
    fix: "In internal/gateslot/template.yaml line 17, change 'true runs the hub's gate.build step first, once per call' to say it runs once per call on this machine and again as the first command of each run of the tier sent to the farm. In pattern/PATTERN-gate-slot.md line 25, add that a tier run sent to the farm runs the build again as its first command."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/gate-farm.md:143
    summary: The farm guide's list of runs that stay on the hub's machine omits the new rule that a shared_build run of the build alone stays local, and the guide never says a shared_build farm run builds there first.
    fix: "After docs/gate-farm.md line 143, add a line saying a shared_build tier's run goes to the farm and runs the hub's build there first, while a run of the build alone, whose scope selected no test class, stays on the hub's machine."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/doc.go:633
    summary: "The summary-line passage says work done before the tier's command, such as the shared build, is no part of wait, and implies it is outside wall; a farm run's wall now holds its build."
    fix: "After internal/gatecli/doc.go line 634, add a line saying that a farm run's wall holds the build it runs as its first command."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/gatecli/farmroute_test.go:79
    summary: The new build-only case of TestFarmBar is a separate t.Run outside the test's table, though it is one more input and expected reason of farmBar.
    fix: "Add a buildOnly bool field to TestFarmBar's table struct, set tierRun.buildOnly from it where the loop builds the run, move the case into the table as a row, and delete the separate t.Run at lines 79-87."
  - id: F11
    severity: NIT
    class: consistency
    origin: lens:code-correctness
    location: internal/gatecli/farmroute.go#rerunAfterFarm
    summary: "A local build that fails in rerunAfterFarm goes through reportBlocked, whose line says the tier did not run, though its farm attempt ran and kept its own record."
    fix: "In rerunAfterFarm, when runBuild fails and the result is buildFailed, print a line saying the tier's local rerun did not run since the build failed, naming e.buildFailure, and leave the record that reportBlocked writes unchanged."
---

### [MEDIUM] The local rerun's build has no test

**Location:** `internal/gatecli/farmroute.go:373-378`
**Issue:** `rerunAfterFarm` now runs the call's build before the local rerun of a `shared_build` tier.
A tier whose command carries `--no-build` would pass on stale output if that build were skipped, which lands wrong code.
No test of `internal/gatecli` combines a farm rerun with `SharedBuild`.

### [MEDIUM] Merge danger calls a wire format change two-way

**Location:** `_lym/landing/summary.md:56`
**Issue:** `farmwire.TierCommand` gains `env` and `ProtocolVersion` goes from 7 to 8 (`internal/farmwire/messages.go:9`, `internal/farmwire/runmessages.go:58`).
The farm server, a separate binary, reads that message.
The rubric makes a `two-way` door a finding when the diff changes a format another binary reads.

### [MEDIUM] The board entry asks for one build on the farm host; the diff builds per run

**Location:** `internal/gatecli/farmroute.go:298-303`
**Issue:** The entry reads "send the shared build's inputs with the tier and build once on the farm host".
`farmBuild` gives every `shared_build` farm run the whole build, `rerunOnFarm` gives each budget re-run the build again, and the farm keeps no output between runs (`docs/dotnet-hub.md:109`).
The change description chooses this on purpose.
Whether that meets "once" is the parent's call: keeping the build across runs is more work than this diff.

### [LOW] A farm build sees the tier's env

**Location:** `internal/gatecli/farmattempt.go:169-188`
**Issue:** The build command's base env is the run's sent env, `farmEnv(tierCommandEnv(...))`, which carries the tier's env and test-cache GOFLAGS (`internal/farmserve/runner.go:155`).
A local build gets `env` plus the build's env alone (`internal/gatecli/build.go:51`).

### [LOW] A farm build's timeout or crash is told as the tier's

**Location:** `internal/gatecli/farmattempt.go:425-494`
**Issue:** `finishTierRun` prints `TierTimeoutLine` with the summed bound.
`runnerCrash` (`internal/gatecli/tierrun.go:651`) reads a build killed by a crash signal as a test-runner crash, so `farmRerunCause` says it "judges no code".

### [LOW] Placement compares farm walls with the build against local walls without it

**Location:** `internal/gatecli/doc.go:268`
**Issue:** `newRunHistory` skips build records (`internal/gateslot/chooser.go:208`), so a local tier's figure excludes the build.
A farm record's `WallSec` now includes the build.

### [LOW] Template and rule text still say once per call

**Location:** `internal/gateslot/template.yaml:17`
**Issue:** Both the template's `shared_build` text and `pattern/PATTERN-gate-slot.md:25` say the build runs once per call.

### [LOW] The farm guide omits the new routing

**Location:** `docs/gate-farm.md:143`
**Issue:** The list of runs that stay on the hub's machine does not name the build-only rule.

### [LOW] The wait and wall passage predates builds inside a farm run

**Location:** `internal/gatecli/doc.go:633`
**Issue:** The passage on work done before the tier's command does not cover a farm run, whose wall holds its build.

### [LOW] The build-only case sits outside TestFarmBar's table

**Location:** `internal/gatecli/farmroute_test.go:79-87`
**Issue:** The case is one more row of the same function's table.

### [NIT] A failed local build after a farm attempt says the tier did not run

**Location:** `internal/gatecli/farmroute.go:374-376`
**Issue:** `reportBlocked` prints "tierN did not run, since the build failed" (`internal/gatecli/build.go:108`), though the farm attempt ran.

## Rejected

- The scope lens found every change traced to the entry's goal; the "build once" point is kept above as a handler `decision` finding, not as unrequested scope.
- The removed "shared build" row in the life-cycle test's stay-local list is no loosened check: a positive assertion on the same tier replaces it in the same test.
- The research report's closing bullet "Let a `shared_build` tier run its build on the farm" is not flagged: the report records the trial as run, and its preamble and index entry carry the change.
