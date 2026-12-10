---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:131
    summary: D6 folds each family into one broad test, but a family test that keeps a t.Setenv step must run serially, so the fold works against D6's own 1 s serial bound and D1's 12 s figure, and the support log leaves the mechanism to Plan
    fix: "In D6, settle the serial steps here instead of in Plan. Name the families whose tests call t.Setenv (hub events and notices in hubevents_integration_test.go and notifystamp_integration_test.go; the pusher in pusher_integration_test.go and prepush_skip_integration_test.go; the records in discussionrecord_integration_test.go; the wiring in entrylabels_integration_test.go and commitstatus_integration_test.go). State the rule: a step that sets a process environment variable stays out of its family's parallel broad test and goes in one serial test per family, because Go's t.Setenv panics under a test or ancestor that called t.Parallel. State that this serial test is held to the 1 s bound, or name the steps whose variable reaches the code another way. In support-log.md Turn 5, change the existing-paths 1 line to say the mechanism is now settled in D6. Unverified: the time each of these serial tests takes after ba53a2d4d, since no call measured the package alone after it."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:142
    summary: "D6's \"No serial top-level test runs longer than 1 s alone\" names no command that measures it and no acceptance criterion, so the reviewer must infer the check"
    fix: "In D1, add the measurement of the serial bound: every top-level tier1 test that never calls t.Parallel is read from the --- PASS lines of D1's package calls, and one above 1 s is run alone with -run '^<Test>$' added to D1's command. In ## Acceptance criteria, extend the D6 bullet: each serial top-level tier1 test's --- PASS time in D1's calls, or alone when it reads above 1 s there, is at most 1 s, and the change states it."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:86
    summary: "D4 counts fourteen TestFinalizeQueue_* tests plus two TestFinalize_IndexRow* tests, sixteen in all, but the package holds twelve plus two, fourteen in all; the acceptance criterion's phase mapping names the wrong set"
    fix: "In D4's first line write \"The twelve `TestFinalizeQueue_*` tests and the two `TestFinalize_IndexRow*` tests\"; in D4's line 101 change \"the sixteen tests\" to \"the fourteen tests\"; in the D2, D3, D4 acceptance bullet change \"the sixteen queue and index-row tests\" to \"the fourteen queue and index-row tests\"."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:60
    summary: "D2's critical effect kind \"a landing pushed behind origin\" keeps one real-git step, but no flow of D4 and no step of D5's stay list names it, and no acceptance criterion checks that each critical kind has its step"
    fix: "Name the kept step for this kind in the flow that holds it: either a step of D4's batch flow, or one of D5's kept steps, written out as the case it lands, and add it to D5's stay list when it is D5's. Then add to the D2, D3, D4 acceptance bullet: each of D2's four critical effect kinds is a named step of a kept flow. Site not found — which existing step of internal/loomcli's queue or parent push tests proves this kind; the fixer reads finalize_queue_integration_test.go and parentpush_integration_test.go for a landing pushed onto a parent origin moved ahead, and if none exists, D2 drops the kind or D4 names it as a new step."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:190
    summary: "D11 has tasks 1 and 2 hold D1's 6 s bound, but D1 finds the tests to run alone from \"those calls\", its package calls, which D11 gives to task 3, so tasks 1 and 2 have no defined call to read their flows' times from"
    fix: "In D11's closing paragraph, say how tasks 1 and 2 read the bound: each makes D1's tier1 package call once with D1's command and its overlap rule, reads the --- PASS line of every flow it writes, and runs each above 6 s alone with -run as D1 says. In the D1, D4, D5, D6 acceptance bullet, replace \"in those calls\" with \"in the task's own tier1 call under D1's command, or task 3's package calls\"."
  - id: F6
    severity: MEDIUM
    class: consistency
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:153
    summary: "D7's \"Every test that needs stencils takes them from the per-binary cache\" and its acceptance criterion cover every test, but tier0 tests in start_driver_test.go, halt_test.go and gatefixer_test.go and the tier1 stencilpins_integration_test.go seed stencils themselves, and the cache lacks start_driver_test.go's engine block copies"
    fix: "In D7, narrow the stencil sentence to the hubs tier1 and tier2 tests copy: \"Every tier1 and tier2 hub that needs stencils takes them from the per-binary cache in internal/loomcli/hubfixture_helper_test.go\". In the D7 acceptance bullet, replace \"no test seeds stencils outside the per-binary cache\" with \"no tier1 or tier2 hub is seeded with stencils outside the per-binary cache\". Tests that build no hub, such as stencilpins_integration_test.go's temp directory, keep their own seed."
  - id: F7
    severity: LOW
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:34
    summary: "D1's overlap rule reads only this hub's gate run records \"as the study read them\": it names no source for a run's end time, and it cannot see a gate run of another hub on the machine, which raises a figure as much"
    fix: "In D1, name where the overlap is read: the tier run records in the board's gate run directory that lym gate report reads, comparing each record's start and end with the call's span. State the bound: a gate run of another hub on the machine is not in these records, and the call's stated 1-minute load average is the only sign of it, so a call whose load is far above the others is made again. Unverified: that the tier run records hold an end time; lym gate report --help names only the start in its calls list."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:138
    summary: "D6 says the fold cuts no step, yet moves rules still tested only through a hub to internal/loomcore per D3, whose trigger and bound cover only a rule a cut step held"
    fix: "In D6, replace \"The fold cuts no step, so no check is lost.\" with the rule it follows: the fold cuts only the hub steps whose rules D6 moves to internal/loomcore, and those rules move under D3's extraction and bound; every other step is kept. In D3's first sentence, add D6's moves beside the cut steps, so D3's bound covers them."
  - id: F9
    severity: LOW
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:109
    summary: "D4's accepted loss of the two I/O failures includes the failed entry removal, whose phase pins that the queue entry stays after a failed removal, which guards the landing queue's state and then has no test at any tier"
    fix: "In D4, keep the failed entry removal as a step of the lone landing flow, the queue entry left after the removal fails, and drop it from the accepted loss; keep the queue directory that is a file in the loss. Evidence: internal/loomcli/finalize_queue_integration_test.go:1090-1094."
---

### [MEDIUM] D6's fold makes serial families, and the mechanism is left to Plan

**Location:** `_lym/discussion/decision-record.md:131`
**Issue:** Several D6 families hold tests that call `t.Setenv`, which Go refuses under a parallel test or ancestor.
A folded family test that keeps such a step runs serially, its steps summed, against D6's 1 s serial bound and D1's 12 s figure, since a serial phase adds its whole length to the package.
The support log's Turn 5, existing-paths 1, leaves the mechanism to Plan: a fact the design rests on, deferred.
The walkthrough lens rated this BLOCKING; it is MEDIUM here, because the record can settle it with a rule of its own, such as one serial test per family for the env-var steps, without new research beyond what the code shows.

### [MEDIUM] D6's 1 s serial bound has no measuring command or criterion

**Location:** `_lym/discussion/decision-record.md:142`
**Issue:** D1 measures package figures and the 6 s bound; nothing measures the 1 s serial bound, and the D6 acceptance bullet omits it.
The reviewer is left to infer the check, which the rubric flags.

### [MEDIUM] D4 counts sixteen queue and index-row tests where the package holds fourteen

**Location:** `_lym/discussion/decision-record.md:86`
**Issue:** `internal/loomcli` declares twelve `TestFinalizeQueue_*` tests and two `TestFinalize_IndexRow*` tests.
The study's "fourteen" counts both kinds together; D4 read it as fourteen queue tests plus two, and the D2, D3, D4 criterion inherits "sixteen".

### [MEDIUM] D2's "a landing pushed behind origin" has no named kept step

**Location:** `_lym/discussion/decision-record.md:60`
**Issue:** The other three critical kinds map to named steps: the parent lock released during the gate in the batch flow, the dropped commit landed again in the lone landing flow, and the file the restore refuses in the failed batch flow.
This kind maps to none in D4 or D5, so it can be cut with nothing to catch it.

### [MEDIUM] Tasks 1 and 2 have no call to hold D1's 6 s bound with

**Location:** `_lym/discussion/decision-record.md:190`
**Issue:** D1 picks the tests to run alone from its package calls, and D11 assigns those to task 3.
Tasks 1 and 2 must hold the bound for their flows but have no defined call, and the D1, D4, D5, D6 criterion reads "in those calls".

### [MEDIUM] D7's stencil rule and criterion cover tests that cannot or need not use the cache

**Location:** `_lym/discussion/decision-record.md:153`
**Issue:** Tier0 tests seed stencils directly, and `start_driver_test.go` adds engine block copies that `seedStencilCopies` does not hold.
The tier1 `stencilpins_integration_test.go` seeds a temp directory, not a hub.
The criterion "no test seeds stencils outside the per-binary cache" fails against them, though D7 and the Scope mean tier1 and tier2 hubs.

### [LOW] D1's overlap rule names no record source and misses other hubs

**Location:** `_lym/discussion/decision-record.md:34`
**Issue:** "As the study read them" points to a method the study also did not spell out, and `lym gate report` lists a call's start only.
A gate run of another hub on this machine never shows in this hub's records, so the guard admits a loaded call.

### [LOW] D6's "the fold cuts no step" contradicts its own moves to internal/loomcore

**Location:** `_lym/discussion/decision-record.md:138`
**Issue:** D6 moves hub-tested rules to `internal/loomcore` "per D3", but D3 triggers only for a rule a cut step held, so either steps are cut or D3's bound does not cover the moves.

### [LOW] The failed entry removal guards queue state and is lost outright

**Location:** `_lym/discussion/decision-record.md:109`
**Issue:** The phase at `internal/loomcli/finalize_queue_integration_test.go:1090-1094` asserts the queue entry survives a failed removal.
Losing it leaves no test of that guard at any tier.
Per the rubric's single-case rule, this guards run state, so it is a finding, and not BLOCKING.

## Rejected

- Focus entry 1, D11 and the Auto-mode assumptions: not a defect. The run is a motif run, which makes the record a Sketch (`docs/overview.md`, the Sketch and raddle lines); D11 recommends a split the operator makes, files and promotes nothing, and D10's updates edit the study and `docs/research/README.md`, never this task's board entry. The criteria address the filed tasks' changes, which matches.
- Focus entry 2, D1's measurement reaching the changed path: `-count=1` defeats the test cache and the `-v` `--- PASS` lines show each test ran; the git trace is pinned to the study's B02 call, and the existing-paths lens found nothing in the gate or git kits that strips `GIT_TRACE2_EVENT`. Only the overlap method remains, F7.
- Focus entry 5, tool and code facts: `HostOf` and `Gate.Wait`'s empty-host return are pinned by `internal/hostwait/hostwait.go` and `TestHostOf`; the per-binary cache is `seedStencilCopies`; D8's pattern is `internal/fabricengine/builderbudget_test.go`, which counts call sites as D8 says; the before figures and `ba53a2d4d`'s lack of figures match the study and the commit message. Each task measures its own before count under D1, so no before figure is deferred.
- Focus entry 6, leanness: the lens-review list lives in the support log, which is where review deliberation belongs; no decision-record rationale restates deliberation the plan writer cannot use.
