---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: copyHub and copyRegistered now return hubforge.CopyHub and hubforge.CopyRegistered unchanged; stampRunningBuild and its imports are gone, so no test in the file writes another module's records.
  - id: F2
    status: resolved
    answer: The row RunCoveredByALivePauseWithAHoldReadsCoveredSincePausedWithTheHold writes a live entry through pauserecord.Update and asserts Covered, PausedSince and PauseHold from DobbyRuns against literals; it passed at tier1 in this round's run.
  - id: F3
    status: resolved
    answer: The otherRuns field keeps the seven leave-out rows at 0 and the row ARunThatHoldsASlotCounts wants OtherRuns 1, so a rig that never lists the run fails that row; the fixed-differently shape asserts the same value and passed at tier0 in this round's run.
  - id: F4
    status: open
    answer: The fix round changed no production decision and no further fixture cost; the summary still states the 10 s tier1 target is unmet and offers only one unnamed 10.5 s wall figure for the final tree.
  - id: F5
    status: open
    answer: The comments now say the serial catch-up and pusher tests add nothing beyond the closed '.' shape, but TestNotifyRunParent_CarriesTheRunsAutonomy is serial (it calls t.Setenv) and copies beamTemplate through noticeHub, so the serial phase builds three templates, not the two the summary names.
findings:
  - id: F1
    carries: F4
    severity: MEDIUM
    class: design
    location: internal/battencli/dobbyreads.go#HubSlots
    summary: The diff still does not make the speed change the goal asks for; only statusRunView moved into code that does no I/O, HubSlots' leave-out rules stay inline in an I/O loop, and the final tree has no two-run tier1 measurement
    fix: "In internal/battencli/dobbyreads.go extract the slot decision of HubSlots' loop (lines 170-203: entryEnded, runTakesNoSlot, state cancelled, state done with the driver lock unheld, OwnedElsewhere, and parkedHoldsNoSlot's result) into a pure function of package battencli that takes the already-read facts (entry and onBoard, the run's state, whether its driver lock is held, whether it is owned elsewhere, whether it is parked and holds no slot) and returns whether the run holds a slot; HubSlots does the reads and calls it. Pin its rows in a tier0 table in internal/battencli/hubslots_test.go, and drop the tier0 temp-dir rows of TestHubSlots_CountsARunThatHoldsASlotAndLeavesOutOneThatHoldsNone that the pure table then covers, keeping one counting and one leave-out row over the temp-dir prime. Then measure the final commit with 'lym gate test --wait --no-carry --host local --tier <n> ./internal/battencli -- -count=1 -v', two runs each of tier0 and tier1, and replace the after rows of _lym/landing/summary.md's table with them. Unverified: whether the decision record's granted calls cover those runs; the record grants 2 tier1 calls on the final commit plus 1 spare, and the summary reports one final-tree tier1 run, so if no granted call is left, state in the summary that the final tree has the one 10.5 s run only and keep the unmet-target sentence."
  - id: F2
    carries: F5
    severity: LOW
    class: consistency
    location: internal/battencli/hubtemplates_integration_test.go:26
    summary: The comments and the summary say the serial tests build only the '.' shape and alphaBetaHub, but the serial TestNotifyRunParent_CarriesTheRunsAutonomy copies beamTemplate through noticeHub, so the serial phase builds a third template
    fix: "In internal/battencli/hubtemplates_integration_test.go replace lines 26-28 ('The serial catch-up and pusher tests copy this template.' / 'They add none beyond the closed \".\" shape the other serial tests copy.' / 'A template's build in the serial phase delays every parallel test.') with two lines that carry the reason and no count: 'The serial catch-up and pusher tests share this template:' and 'a template a test without t.Parallel copies first is built in the serial phase, which delays every parallel test.' In internal/battencli/teardownpush_integration_test.go:192-193 replace the two comment lines with one: '// The serial catch-up tests share this template, so this serial test builds none of its own.' In _lym/landing/summary.md line 22 replace 'so they add no template beyond the closed `.` shape the other serial tests copy; the serial phase builds those two.' with 'so they build no template of their own; the serial phase builds three: the closed `.` shape, `alphaBetaHub`, and `beamTemplate`, which `TestNotifyRunParent_CarriesTheRunsAutonomy` copies through `noticeHub`.'"
---

### [MEDIUM] The package's decisions are still not moved to I/O-free code, and the final tree is not measured twice

**Location:** `internal/battencli/dobbyreads.go#HubSlots`

**Issue:** Carries F4, which the parent ruled in scope.
The fix round touched only tests and comments, so the state F4 described stands.
The goal asks to move the package's decisions into code that does no I/O and to give two before-and-after runs each.
`statusRunView` is the one extraction.
`HubSlots`' leave-out rules (`dobbyreads.go:170-203`) still interleave lock reads, owner reads and the parked judgment in one loop.
The tier0 table reaches them only through a temp-dir prime.
The summary's after rows predate the fix round by its own account, and the final tree has one tier1 figure, a 10.5 s wall with no test time and no second run.

### [LOW] The serial-phase template count still omits beamTemplate

**Location:** `internal/battencli/hubtemplates_integration_test.go:26`

**Issue:** Carries F5.
The fixer applied F5's wording, but that wording rested on an incomplete list of serial tests.
`TestNotifyRunParent_CarriesTheRunsAutonomy` (`noticestamp_integration_test.go:123`) calls `t.Setenv`, so it cannot run in parallel, and it calls `noticeHub`.
This diff changed `noticeHub` (`notices_integration_test.go`) to copy `beamTemplate`.
`beamTemplate` is therefore built in the serial phase too.
`hubtemplates_integration_test.go:26-28`, `teardownpush_integration_test.go:192-193` and the summary's line 22 each claim the serial phase adds nothing beyond the `.` shape and `alphaBetaHub`.
Before this change the test copied the `.` shape and added its three unpushed pairs itself, so its serial cost is about the same and only the claim is wrong.

## Rejected

- `copyHub` and `copyRegistered` are now pass-throughs to hubforge with no added behaviour, so they could be inlined. This is a NIT at most, and an incremental round raises only BLOCKING new findings.
- The new F2 row builds its pause record through `pauserecord.Update`, the record's own writer, so it is no stand-in for another module's state.
- Focus entries 1–3 are judged above under F1–F3 of the prior list. `go test` through `lym gate test --tier 0 --tier 1 ./internal/battencli` with a `-run` filter over the changed tests passed: 37 tests, exit 0.
