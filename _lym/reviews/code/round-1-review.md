---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: cmd/lym/daemonwakeups_test.go#unboundedWaitFiles
    summary: validateprogress.go starts a time.NewTicker that lives as long as the validate-plan run, but the file is not in unboundedWaitFiles and the loop is not listed in PATTERN-daemon-wakeups, so the guard fails at Parent-Align
    fix: "Add \"internal/loomcli/validateprogress.go\" to the unboundedWaitFiles slice in cmd/lym/daemonwakeups_test.go. In pattern/PATTERN-daemon-wakeups.md, under \"What counts\", add a bullet for the validate-plan stage reporter in internal/loomcli/validateprogress.go: after a three-second quiet period it names the running stage, and it wakes every fifteen seconds while the run lasts and spawns nothing."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/loomcli/validateprogress_test.go#TestValidatePlanCmd_NamesItsStagesOnStderrPastTheQuietPeriod
    summary: neither timer-driven behaviour of stageReporter is tested, the stage named once the quiet period runs out and the repeat every interval, and neither is the promise that nothing is written after end returns; removing r.name(false) or the ticker loop leaves both rows green
    fix: "Add a test in internal/loomcli/validateprogress_test.go (package loomcli, tier0) that drives a stageReporter built with a short quiet and repeat and an advancing fake clock (a now func returning a time the test moves forward). Call start on a buffer and report a stage. Wait on a signal, for example by polling the buffer with a deadline and never with a fixed sleep, until the quiet-timer line and then a repeat line appear. Assert both lines exactly, with a nonzero elapsed field such as \"validate-plan: 5s: <stage>\". Then call the end function, report another stage, and assert that no line is added."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/loomcli/wiring.go#wireLightweight
    summary: the production wiring that gives validate-plan its reporter sits behind a !testing.Testing() switch, so no test reaches it, and dropping or inverting the switch fails nothing; the entry's first ask is unpinned in the shipped binary
    fix: "Pin the shipped wiring. In a tier1 test file of internal/loomcli that already imports internal/testkit/lymbin (smoke_helpers_test.go shows the helpers), run the built lym binary's `loom validate-plan` over a fixture run. Make the run outlast the three-second quiet period without waiting out a production duration: the slotted type load's slot wait is one way, by holding the hub's only gate slot from the test. Assert that stderr carries a line opening with \"validate-plan: \" and that stdout is the envelope alone. Unverified: whether a hub fixture of the lymbin smoke tests can hold the gate slot that wireLightweight's hubgeom.GateSlots(location) pool reads. If it cannot, the alternative is to drop the testing.Testing() switch, build the reporter in wireLightweight always, and have start skip writing when out is the same writer as cmd.OutOrStdout(), which clihelp.Execute sets. A tier0 test then asserts the reporter is non-nil after wireLightweight."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The change description's blast radius `loom` names less than the diff can break. The slot-wait bound changes the caller-uncovered type load of every NewSlottedIndex caller, and that covers webster's and weaver's plan gates (internal/loomcli/wiring.go:739,884; internal/webstercli/wiring.go:161,291) as well as loom's."
    fix: "In _lym/landing/summary.md, under ## Merge danger, change the line to \"**Blast radius:** planglyph\". The plan-gate type load every caller shares lives in that package. Leave the Door line as two-way: the diff changes no record or board format, no config meaning, deletes no data and pushes nothing outward."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/planglyph/glyphchain_test.go#TestGlyphChain_CallerCoverage
    summary: the scan-fallback stage, which names the failure that sent caller-uncovered to the scan, has no assertion, although both slot-failure rows already capture or could capture the stages
    fix: "In TestGlyphChain_CallerCoverage's heldGate branch, also assert that stages contains a stage opening with \"caller-uncovered and delete-before-reference checks by import-path scan, the type load having failed: no gate slot held within 20ms\". Leave the go list and reference-checks stages to the tier that runs go list. Those stages are only reached past a held slot, which the untagged tier's failing loader never reaches."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/planglyph/typesload.go#acquireSlot
    summary: "acquireSlot wraps every Acquire error as \"no gate slot held within 1m0s\". So an unreadable gate.yaml, slots 0, an uncreatable slot directory or a queue-ticket failure is reported in the Warn log and the scan stage line as a timed-out wait."
    fix: "In acquireSlot in internal/planglyph/typesload.go, add the \"no gate slot held within %s\" wrapping only when errors.Is(err, context.DeadlineExceeded). Return any other Acquire error unwrapped, or wrapped as \"acquire a gate slot: %w\". Add the errors import."
  - id: F7
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/loomshed/plancontext.go#patternStage
    summary: "The entry asks the output to say when a check waits on a subprocess. But the PATTERN stage, which runs git through PatternBaseReader's merge-base read and patternlint.OverviewAt, and the rework HEAD read, which runs git through fabricengine.CommittedAnchoredFile, name no subprocess."
    fix: "In internal/loomshed/plancontext.go, reword patternStage to \"PATTERN checks against the decision record and the base PATTERN.md, read through git\" and reworkHeadStage to \"read the plan committed at HEAD through git\". Update the expected PATTERN line in TestValidatePlanCmd_NamesItsStagesOnStderrPastTheQuietPeriod to match."
  - id: F8
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/planglyph/index.go#ValidateFormat
    summary: after the type load reports the reference-checks or scan stage, the rest of validateFormatAfter, CheckCardFabricReference and CheckFabricVocabularyName still run under that stage's name, so the stage shown is stale over that work
    fix: "In index.ValidateFormat and index.ValidateRework in internal/planglyph/index.go, report formatChecksStage again right after validateFormatAfter or validateRework returns, before the CheckCardFabricReference call."
---

### [BLOCKING] Stage reporter's ticker is outside the declared unbounded-wait files

**Location:** `cmd/lym/daemonwakeups_test.go#unboundedWaitFiles`, for the ticker at `internal/loomcli/validateprogress.go` in `start`.

**Issue:** `PATTERN-daemon-wakeups` holds that a production `time.NewTicker` outside `unboundedWaitFiles` fails the guard, whose way forward is to list the loop in the same commit.
The repeat ticker lives as long as the run, past the one-minute bound the rule exempts, since the slot wait alone can take a minute and the go list load three more.
The guard carries `//lym:only parent-align finalize`, so the gate that ran on this tree did not decide it; it would fail first at Parent-Align.

### [MEDIUM] The reporter's timer behaviours are untested

**Location:** `internal/loomcli/validateprogress_test.go#TestValidatePlanCmd_NamesItsStagesOnStderrPastTheQuietPeriod`

**Issue:** The `quiet: 0` row makes every `report` write at once, and the `quiet: time.Hour` row never fires a timer.
So the quiet-period line, the repeat line, a nonzero elapsed field and the no-write-after-end contract have no test.
The first two are the behaviour the entry asks for: a slow run names its check once it passes a few seconds.

### [MEDIUM] Production reporter wiring is reached by no test

**Location:** `internal/loomcli/wiring.go#wireLightweight`

**Issue:** `c.progress = newStageReporter()` runs only when `!testing.Testing()`, so every test binary skips it.
The test builds its own `stageReporter`, which pins the reporter but not that the shipped verb has one.

### [MEDIUM] Blast radius names only loom

**Location:** `_lym/landing/summary.md`

**Issue:** The description's own Design decisions section says the bound applies to the webster and weaver indexes too.
A wrong bound or fallback therefore changes those gates' caller-uncovered verdicts, which the one-word blast radius `loom` does not cover.

### [LOW] Scan-fallback stage unasserted

**Location:** `internal/planglyph/glyphchain_test.go#TestGlyphChain_CallerCoverage`

**Issue:** The heldGate row captures the stages but asserts only the slot-wait line.
The stage that says the check fell back to the scan, and why, is the line a reader of a slow run acts on.
It is cheap to pin in the same row.

### [LOW] Every slot-acquire failure is reported as a timeout

**Location:** `internal/planglyph/typesload.go#acquireSlot`

**Issue:** `Pool.Acquire` returns `prepare`, `readLimits`, `lockIsHeld`, `outranked`, `tryAcquireAny` and `queueTicket` errors at once, with no wait (`internal/gateslot/pool.go:140-185`).
The unconditional wrap labels each of them as a wait past the bound.

### [LOW] Git subprocesses on the validate-plan path are not named as such

**Location:** `internal/loomshed/plancontext.go#patternStage`

**Issue:** The PATTERN base read runs git through `PatternBaseReader` (`internal/loomshed/patternplan.go:169-180`).
The rework read runs git through `committedAnchoredReader` (`internal/loomcli/wiring.go:479-482`).
Their stage names say what is checked, not that a subprocess runs, as the entry's third point asks.

### [NIT] Stale stage name after the type load

**Location:** `internal/planglyph/index.go#ValidateFormat`

**Issue:** The loader's last stage stays current over the remaining format checks until `editTestFileStage`.

## Rejected

- code-correctness F2, a blocked stderr stalling the checks while `mu` is held: a stderr nobody drains blocks any CLI that writes to it, cobra's own errors included. The verb's callers read stderr from a terminal or a drained pipe, and the writer under `mu` serialises lines, as it must. That is no defect of this diff.
- code-tests F4, the no-write-after-end contract: folded into F2.

## Focus notes

- Deadline over `Pool.Acquire`: every blocking step polls `ctx`. `sleepPoll` wakes on `ctx.Done`, and the lock tries do not block. The deferred `dropTicket` and the wait-record `os.Remove` leave nothing behind, and no lease can be granted after the deadline, because the loop returns before trying again. No defect.
- Scan versus typed findings across callers: the scan resolves package-level references by import path, and a method matched by name stays informational. This degradation is the documented fallback in `contracts/specs/loom-plan-checks-spec.md` and `internal/planglyph/doc.go`, which the diff extends. Only the blast radius (F4) leaves it out.
- Root cause: the other steps on the path are bounded or CPU-bound. The go list load has a three-minute bound, while quarry, the scan, the seam-test walk and the doc.go walk are CPU-bound. No other unbounded lock wait showed on the path, so the slot wait as the cause is consistent with the code. The description says plainly that it carries no timings, so no improvement claim needs figures.
- `NewSlottedIndex` with a nil pool: equivalent to `NewIndex` in production, plus progress. Its doc comments match.
