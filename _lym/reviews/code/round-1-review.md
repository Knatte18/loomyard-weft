---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: scope
    origin: lens:code-affected-set
    location: docs/research/bug-hunt-gate.md:9
    summary: The diff fixes five faults filed by the gate bug-hunt study, but the study's preamble outcome and its index entry still say nothing has acted on it, against PATTERN-research-preamble.
    fix: "In docs/research/bug-hunt-gate.md, replace the preamble's outcome text (line 9, `open; nothing has yet acted on the study.`) with an outcome that keeps the `open` opening and names the five fixed faults. Example: `open; card-line-kill-reused-pgid, gate-slot-inherit-any-holder, gate-run-record-name-collision, gate-slot-hold-bound-doc and card-verify-plan-edit-doc are fixed; the other filed faults are open.` Keep `status: open`. Put the same outcome text on the index entry's `Outcome:` line in docs/research/README.md:63. Leave the rest of the report unchanged. cmd/lym/researchpreamble_test.go checks that the index outcome agrees with the report's status."
  - id: F2
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/gatecli/test_integration_test.go:1291
    summary: No gate-level test is left of a real descendant gate call running inside its ancestor's held slot without acquiring. That path is the guard against a nested-call deadlock, and the diff turned its only integration case into the negative sibling case.
    fix: "In the `TestGateTest_LiveFlowsOverOneHub` group, add a case beside the sibling subtest: a nested `lym gate test` started as a descendant of the holding gate, whose stand-in record shows `Slot == held.Slot`, so the gate process holds the slot and the nested call inherits it. One way is a new helper env read by the stand-in role (test_integration_test.go:320-340), which makes the holding stand-in start `os.Args[0] test ./nested` as its own child with the gate env it received, then record that child's stand-in record. Unverified: that the stand-in helper can start a gate call with the helper env `startGate` sets (test_integration_test.go:409-417). If that is not practical, merge the positive case into the existing subtest some other way, as long as the nested call is a real descendant of the holder."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: internal/gatecli/doc.go:524
    summary: The new hold bound names one build step under `gate.build.timeout_min`, but a crashed build runs once more after the rerun delay, under a timeout of its own, inside the same hold.
    fix: "In the `gatecli` package doc's Bound lines (doc.go:523-527), say that the hold spans the build step and, when the build crashed, its one rerun after the rerun delay. Each build run is under its own `gate.build.timeout_min`. build.go:42 and build.go:83-92 (`rerunCrashedBuild`) state this behaviour. Keep the per-attempt sentence for the tier's three runs."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/driftengine/steprun.go:310
    summary: "`acquireSlot`'s doc still says a run takes its InheritedSlot whenever the pool reports it as held. The pool now inherits a slot only when the caller's own process or an ancestor of it holds that slot."
    fix: "Reword steprun.go:310 to: `A run whose InheritedSlot this process or an ancestor of it holds, as the pool reports, takes that slot and acquires none.`"
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecore/detach.go:77
    summary: "`PlacementFacts.InheritedSlot`'s doc says it is whether the hub's pool holds the inherited slot, but `placeCall` now also requires the holder to be the call's own process or an ancestor of it."
    fix: "Reword detach.go:77 to: `InheritedSlot is whether the call's environment names a slot of the hub's pool that the call's own process or an ancestor of it holds.`"
---

### [BLOCKING] Research study's preamble and index entry not updated for the faults this diff fixes

**Location:** `docs/research/bug-hunt-gate.md:9`, `docs/research/README.md:63`

**Issue:** The study files `card-line-kill-reused-pgid`, `gate-slot-inherit-any-holder`, `gate-run-record-name-collision`, `gate-slot-hold-bound-doc` and `card-verify-plan-edit-doc` (bug-hunt-gate.md:43-53).
The diff fixes all five.
The preamble's `outcome` and the index entry both still read "open; nothing has yet acted on the study."
`PATTERN-research-preamble` requires a change that acts on a study to update its preamble and its index entry in the same change.
This is a listed constraint, so it is BLOCKING.

### [MEDIUM] Positive inheritance from a real ancestor has no gate-level test

**Location:** `internal/gatecli/test_integration_test.go:1291`

**Issue:** The subtest that showed a nested gate call running inside a held slot now checks the reverse: a sibling's slot is not inherited.
That inversion is right for the sibling case.
But no integration test remains in which the nested call is a real descendant of the holder and runs in the held slot.
`TestInherited` pins only `Pool.Inherited`, with the test process's parent as holder.
It does not cover `run.go:210` setting `exe.inherited` in a real gate process tree, or the nested call's environment pointing at the held slot.
That path keeps a verify command that calls `lym gate test` from deadlocking on a full pool, which is critical.
Per the rubric's test-economy bullet this is MEDIUM at most.

### [LOW] Slot hold bound omits the crashed build's rerun

**Location:** `internal/gatecli/doc.go:524`

**Issue:** The new doc says the hold spans "the call's build step when the tier opts into it, under `gate.build.timeout_min`".
`rerunCrashedBuild` (build.go:83-92) runs a crashed build once more after the rerun delay, inside the same hold, and build.go:42 bounds each build run by its own timeout.
So the doc still understates the longest hold by one build timeout plus the rerun delay.
That is the same kind of understatement the goal's doc fix sets out to remove.

### [LOW] Drift `acquireSlot` doc describes the old inheritance rule

**Location:** `internal/driftengine/steprun.go:310`

**Issue:** The comment says the run takes its InheritedSlot whenever "the pool reports [it] as held".
`Pool.Inherited` now also requires the holder record's pid to be this process or an ancestor of it.

### [LOW] `PlacementFacts.InheritedSlot` doc describes the old inheritance rule

**Location:** `internal/gatecore/detach.go:77`

**Issue:** The field doc says it is whether the hub's pool holds the slot the environment inherited.
The fact `placeCall` writes (detachfront.go:331) now also requires the holder to be the call's process or an ancestor of it.

## Rejected

- code-scope F1, that `Inherited` accepting the caller's own pid is unlicensed scope: the goal's fix targets holders that are unrelated to the caller, and the caller itself is not one. Accepting self is the minimal reading that keeps an existing test passing: `driftengine/capture_test.go:232-235` passes the process's own lease slot. The summary also declares it. It widens nothing an outside process can reach.
- No finding on the `KillTree` bound where the reused id's new leader exited and left members: a dead leader has no start time to match, and that case is the one the record exists for. The summary and the `KillTree` doc state the bound. With `line.json` removed on every normal or cancelled end (`verifyrun.runTied` awaits the group before returning), the case needs a runner death mid-line, the old group emptying, then a pid reuse.
- No finding on a normally ended line's background child no longer being killed by a later supersede: it follows from the goal's "remove `line.json` when the line ends", and the new gatecli doc line states it.

## Focus departures

None. Every focus entry was driven:

- Inheritance callers and the detached runner: descendants hold, and a farm run shares one PID namespace.
- The stat/holder race: the record is written before children start and removed before unlock.
- Windows `IsAncestor`: it walks the parent pids the same way.
- The kill leader check: it compares `fields[19]` (start time) with the leader's recorded start.
- `removeLine` paths: it runs after `awaitGone`; a panic leaves the record for the dead-runner case.
- Stamp uniqueness: `WriteRunRecord` has one production caller.
- Doc bound: F3.
- Tests: F2. The `noProcess` constant is sound, and the `sh` rig leaves a member in the group.
- Commit messages and comments: they match their diffs.
