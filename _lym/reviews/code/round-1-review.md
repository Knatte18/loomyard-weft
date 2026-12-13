---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/creelcli/smoke_broker_test.go:718
    summary: The 5-second cap is also the tented join cap, so steps 5 and 10 now pass only if the host runner records a result, or lists the new strand, within 5 seconds of the call's start
    fix: "Make steps 5 and 10 wait on the outcome rather than on one join that the 5s cap bounds. In step 10 (smoke_broker_test.go:848-856), replace the single hub.list call with an awaitCondition poll over smokePaneWindow that ends once the caller's listing holds a live child other than childGUID. In step 5 (smoke_broker_test.go:716-732), keep the exit-1 and \"ok\":false assertion but, when the call instead exits naming `lym shuttle join`, poll strandbroker.ReadRunResult on the new run directory with awaitCondition over smokePaneWindow and assert kind KindLoomStep and outcome failed from the recorded result. Do not raise brokerKeepWarmCap to cover runner start: five cap waits at 15s already pass the 60-second tier2 package budget. Unverified: how long a host runner under tenter takes to list its strand or record a loom-step result on the gate's hosts (the farm skips this test at approveTenter), and that the hardened steps still fail when the broker path they cover is broken."
  - id: F2
    severity: LOW
    class: design
    origin: handler
    location: contracts/stencils/loom/loom-rubric-plan-review.md:89
    summary: The new bullet checks a config value only against the code that validates the key, which a hub whose repository is not lym's own does not hold, so the review cannot apply it to a lym key there
    fix: "In the bullet at loom-rubric-plan-review.md:88-92, after \"is read against the code that validates that key\", add \", or, for a key of lym's own config where that code is not in the repository, against the limits the key's template comment states\". Unverified: which `lym config` invocation prints a key's template comment to a reviewer; name it in the bullet only once it is read."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: "The blast radius names claudeengine alone, while the diff also changes the Plan-Review rubric every plan review reads"
    fix: "In _lym/landing/summary.md's `## Merge danger` section, replace `**Blast radius:** claudeengine` with `**Blast radius:** agents`, one word covering both the keep-warm cap every agent wait resolves and the rubric every Plan-Review agent applies."
---

### [MEDIUM] The 5-second cap also bounds the tented joins of steps 5 and 10

**Location:** `internal/creelcli/smoke_broker_test.go:718`

**Issue:** A tented caller's runner takes its join cap from the same keep-warm cap (`internal/shuttleengines/access.go:76-77`).
`Runner.join` gives up past it with `ErrJoinCapPassed` (`internal/shuttleengine/brokered.go:239-257`).
A tented start joins until its strand is listed (`brokered.go:333`), and `RunKind` joins until the result is recorded (`brokered.go:174`).
Step 5 asserts the loom step's exit 1 with `"ok":false` and a recorded failed result.
Step 10 reads the listing once, right after the call, and expects a live second child.
Both now hold only when a host runner starts under tenter, and records its result or lists its strand, within 5 seconds; the old cap gave 60.
`brokerCallWindow`'s added 30 seconds widens only the test's own file wait, not lym's join.
The change description states the run time was not measured, and a gate run of the test on the farm skipped it at `approveTenter`, so no run shows these steps hold.

### [LOW] The config-value bullet reaches only limits held in the repository's own code

**Location:** `contracts/stencils/loom/loom-rubric-plan-review.md:89`

**Issue:** The rubric serves Plan-Review on every hub, and lym runs on any repository.
A card in such a hub that sets a lym config key, such as `claude.keep_warm_cap` in a hub's config, has no validating code in the reviewed tree.
The bullet then gives the reviewer nothing to read, while the goal asks plan review to check values "against the config's own limits".
The template comments state those limits, for example `at least 60s` on `keep_warm_cap` in `internal/shuttleengine/claudeengine/template.yaml:8`.

### [LOW] The blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md#Merge danger`

**Issue:** `**Blast radius:** claudeengine` covers the floor change.
It does not cover the new Plan-Review rubric bullet, which every plan review on every hub applies.
A wrong bullet breaks plan review, not the claude engine.
The door, `two-way`, holds: the diff changes no record format, config meaning or outward push, and a revert removes both changes.

## Rejected

- code-affected-set's LOW on `KeepWarmFloorStamp` having no guard test pinning it to `stampedKeepWarmFloor`: the broker smoke test already fails on a rename, since an unstamped build refuses its 5-second cap at launch. A narrow guard would duplicate that coverage, which the rubric's test-economy rule counts against, and a missing test for a single case is no finding.

## Focus verdicts

- Seam (`command.go`): only the linker sets `stampedKeepWarmFloor`. It is unexported, and no code assigns it.
  `KeepWarmFloorStamp` matches the module path in `go.mod` and the variable name.
  The panic on a bad stamp is a fail-loud programmer error on a test build only.
  `checkKeepWarmCap` is the one reader of the floor, and it goes through `keepWarmFloor`. No defect.
- Floor per process: the CLI calls, the daemon and the host runners the daemon starts through `selfexec.LymBinary` run the stamped binary.
  `hub.setConfig` writes in process through `configengine.Set`, which runs no `CheckLoad`.
  The in-pane helper is the unstamped test binary: `BrokerDial` falls back to `DefaultAwaitCap` with a Warn the test binary's logger discards.
  Its list, end and replay requests answer at once, so no assertion changes. No defect.
- Timing: the caps the test waits out are now 5 seconds each, and `brokerCallWindow` is 45 seconds. No comment still assumes 60.
  The stamped build costs one compile that does not reuse the prebuilt binary. On the farm, the test's setup, the build included, ran 3.11s before it skipped at `approveTenter`.
  The join-cap race is F1.
  The commit message's claim matches the constants.
- Rubric bullet: it sits under `## Also flag`, and it makes the reviewer check a value against the validating code. F2 covers the gap.
  "a linker-stamped floor" is given as an example after "such as", which is accurate for `claude.keep_warm_cap`.
  The writer stencils say nothing that conflicts with the bullet. The goal asks only plan review to check values, so no other stencil needs the rule.
- Descriptions: `command.go`, `doc.go`, `template.yaml` and the PATTERN paragraph agree on a 60-second floor that only a linker stamp lowers.
  The paragraph sits under the keep-warm Rule line, inside its "Held by review alone" scope.
  It changes no `PATTERN.md` entry, and this round declares no PATTERN changes, so it needs no declaration.
