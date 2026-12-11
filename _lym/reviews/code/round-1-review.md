---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/gatecli/farmrun_integration_linux_test.go:462
    summary: The farm-rig tests marked //lym:only parent-align finalize no longer run whole anywhere. A narrowed Finalize skips them unless the change reaches internal/gatecli, and the scheduled adopt call skips them by marker. PATTERN-test-speed and the change description still claim they run.
    fix: "Make the scheduled run cover the finalize-only farm-rig tests. Add `upkeep` to the `//lym:only parent-align finalize` marker of each farm-rig test: TestFarmListenerLifeCycle (internal/gatecli/farmrun_integration_linux_test.go:462), TestFarmLeaseFlowsOnOneLiveFarm (:676), TestFarmWorktreeFlowsOnOneLiveFarm (:718) and the test at internal/gatecli/farmpython_integration_linux_test.go:208. The board tidy's scope-marked upkeep call then runs them every beam.board_tidy_every landings, the way internal/farmserve/crashreport_integration_linux_test.go:24 is already marked `//lym:only upkeep`. Rewrite the farm-rig bullet in pattern/PATTERN-test-speed.md:177-179. It should say that a break of the farm path stops at landing when the change reaches internal/gatecli, and that the board tidy's upkeep call on the main branch runs the rigs otherwise. In _lym/landing/summary.md, under Design decisions, the bullet on the adopt key says the `//lym:only parent-align finalize` tests keep running through the guard step. Narrow that claim to the cmd/lym guards and name the farm rigs' upkeep marker. Unverified: that the prime's main worktree can run a farm rig under the upkeep call. I did not read where the upkeep call's tier runs go on the prime."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/beamcli/dobbyprime.go:183
    summary: hubUpkeepCalls returns nil and the error when any one key fails to render, so a refused adopt call also costs the board tidy its upkeep call. Before the diff, the upkeep call depended on the upkeep key alone.
    fix: "In hubUpkeepCalls's loop over keys, log a key whose cfg.AgentGateCall fails with logger.Warn, naming the key and the error. Skip that key and keep the calls that render, and return the error only when the gate config itself fails to load. Update the function's doc comment to say a key that does not render is logged and left out."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/report.go:51
    summary: Four descriptions of the droppable-exemption notice still say only a whole finalize call raises it. budget.go now raises it on a whole adopt call too.
    fix: "Say `a whole-tree call of the finalize or adopt key` in place of the finalize-only wording at each site: internal/gatecli/report.go:51 (help text), internal/gatecli/doc.go:661, internal/gateslot/budgetrecord.go:44 (the BudgetNoticeDroppable comment) and pattern/PATTERN-test-speed.md:314."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-test-speed.md:58
    summary: The gate-key table lists only `lym adopt check` as the caller of the adopt key, but the prime's board-tidy agent now runs it too.
    fix: "In the `adopt` row of the table at pattern/PATTERN-test-speed.md:58, add the board-tidy agent's whole-tree call on the main branch, every beam.board_tidy_every landings, beside `lym adopt check <subject>`."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/beam/beam-fragment-board-tidy-upkeep.md:8
    summary: The upkeep step says one call runs the tests that need not stop a task and one runs the whole tree. hubUpkeepCalls often renders only one of those calls, so the prompt describes a call the agent was not given.
    fix: "Replace line 8 with wording that holds for one or two calls, for example: `A call of the upkeep key runs the tests that need not stop a task; a call of the adopt key runs the whole tree, since each landing's gate runs only over what its change reaches.`"
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/beam/beam-fragment-board-tidy-no-upkeep.md:2
    summary: The no-upkeep fragment's comment says the prime gets it in a hub whose gate config cannot find the marked tests. Now the prime gets it only when the hub also declares no tier.
    fix: "Change the comment's second line to say the prime gets this fragment in a hub whose gate config neither finds the marked tests nor declares a tier."
  - id: F7
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: "The blast radius `landing` names less than the diff can break: it also changes the prime's board-tidy prompt and its upkeep calls, and it removes a `lym gate test` flag."
    fix: "Set the `**Blast radius:**` line in _lym/landing/summary.md to the one word `gate`, which covers the Finalize gate, the gate CLI and the board tidy's scheduled gate calls."
---

### [BLOCKING] The finalize-only farm-rig tests drop out of both landing and the schedule

**Location:** internal/gatecli/farmrun_integration_linux_test.go:462

**Issue:** The farm-rig tests are marked `//lym:only parent-align finalize`, and none carries `//lym:guard`: both files have zero guard markers.
Before this diff, most Finalize calls ran the whole tree, so these tests ran at nearly every landing.
`pattern/PATTERN-test-speed.md:177-179` states the guarantee: "A break of the farm path still stops at landing".
Now every trusted landing runs `--diff`, and the impacted set reaches internal/gatecli only through its test import graph.
That graph holds farmwire, farmcore, farmlisten and farmkit, but not farmserve or cmd/lymfarm, the server binary that `lymbin.BuildFarm` builds.
impactset widens for a binary only for `cmd/lym` (`internal/impactset/doc.go:24-27`).
So a change to farmserve or cmd/lymfarm alone lands without these tests.
The scheduled whole-tree call, `lym gate test --gate adopt`, skips them by marker.
The goal asks to run the whole tree on a schedule in place of whole landing gates, and the schedule misses exactly these tests.
The change description says such tests keep running at landing through the guard step, which is true only of the cmd/lym guards.

### [LOW] A failed adopt render drops the upkeep call too

**Location:** internal/beamcli/dobbyprime.go:183

**Issue:** The loop returns on the first `AgentGateCall` error, and `daemon.upkeepCalls` then runs no upkeep at all.
A gate config whose adopt key does not render now costs the marked upkeep tests that rendered fine before the diff.

### [LOW] The droppable-notice descriptions still name finalize alone

**Location:** internal/gatecli/report.go:51

**Issue:** `budget.go` now also marks a whole adopt call droppable, and `template.yaml` says so.
`report.go:51`, `gatecli/doc.go:661`, `gateslot/budgetrecord.go:44` and `PATTERN-test-speed.md:314` still describe a whole finalize call only.

### [LOW] The gate-key table omits the board tidy's adopt call

**Location:** pattern/PATTERN-test-speed.md:58

**Issue:** The row lists `lym adopt check` alone, while `hubUpkeepCalls` now gives the board-tidy agent an adopt call.

### [LOW] The upkeep step's wording assumes two calls

**Location:** contracts/stencils/beam/beam-fragment-board-tidy-upkeep.md:8

**Issue:** A hub with Go's extras and no tier renders only the upkeep call.
A hub without Go's extras but with tiers renders only the adopt call.
In either case the prompt says "one runs the whole tree" or "one runs the tests that need not stop a task" about a call the agent was not given.

### [LOW] The no-upkeep fragment's comment is stale

**Location:** contracts/stencils/beam/beam-fragment-board-tidy-no-upkeep.md:2

**Issue:** A non-Go hub that declares tiers now gets the upkeep fragment with the adopt call, not this fragment.

### [LOW] The blast radius is narrower than the diff

**Location:** _lym/landing/summary.md#Merge danger

**Issue:** The diff can also break the prime's board tidy, through its prompt and its upkeep calls, and `lym gate test` callers, through the removed `--tier0-base` flag.
`landing` names only Finalize.
The `two-way` door holds: no record format, config meaning, data deletion or outward push is involved.

## Rejected

- The parent-commits case: --diff after the merge-in diffs from the merged parent tip, so the parent's commits leave the diff. Rejected: a break between a parent commit and the task's change shows in a package that reaches the change, and the trust check still reads the pre-merge diff, which includes the parent commits.
- A persistent `fz.gate.overDiff` leaking into another gate. Rejected: each pass sets it again in gateAndFix, and the batch chain gate builds its own gate through newBatchGate.
- File-length ratchet. Rejected: the entry was lowered to 1669, which matches `wc -l` of finalize.go, so it only shrinks.
- Description scope. Rejected: the diff touches neither Describe nor the darn recipe, as the Added after Discussion entry asks, and the gatecli, gatecore and verifytree removals delete code only the old rule used.
- Leftover tier0-base references in docs/research. Rejected: they sit in historical reports, whose text PATTERN-research-preamble leaves as it was.
