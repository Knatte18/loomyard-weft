---
verdict: BLOCKING
prior:
  - id: F1
    status: resolved
    answer: "D6 now bounds the serial top-level tier1 tests' summed --- PASS time at 6 s beside D1's 6 s flow bound (decision-record.md:170-172), D1's rationale states the floor (decision-record.md:57-58), Constraints records each serial time with its load of 11.86 on 12 cores, its start and commit ba53a2d4d (decision-record.md:247-259), the halting Open risks bullet is gone, and the 'pays their sum either way' clause became the sharing rule (decision-record.md:162). The fixed-differently measurement holds: the record's twelve tests plus the flaky queue test are exactly the package's serial top-level tier1 tests, and with no parallel test selected go runs each alone."
  - id: F2
    status: resolved
    answer: "D1 applies the overlap and load rules to every timed call, the -run alone calls included (decision-record.md:44-45), and D11 names the command, overlap rule and load rule (decision-record.md:228). The live-run gap is closed: lym gate status lists the hub's held slots (internal/gatecli/status.go), and a tier run writes its record inside its slots (internal/gatecli/run.go:811 runs before the deferred releaseSlot at run.go:754), so a run live at either read holds a slot and one that ended between the reads has its record written."
findings:
  - id: F3
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md:175
    summary: "D6 states that setup before each parallel test's t.Parallel and the per-binary template builds fall outside both bounds, but both bounds read --- PASS lines, and go's duration includes the time before t.Parallel (testing.go Parallel adds it, go1.26.8) while hubforge builds a template synchronously inside the first test that copies it (internal/hubforge/template.go:156-177). So D4's flows, each over its own registered template, carry their template build on the --- PASS line D1 holds to 6 s alone, which D1's split remedy cannot cut, and the record tells the plan the opposite."
    fix: "In D6, replace decision-record.md:175-176 with: 'A test's --- PASS line holds its setup before t.Parallel and the build of every template it is the first to copy, since go adds the time before t.Parallel to the test's duration (go1.26.8 src/testing/testing.go, func (t *T) Parallel) and internal/hubforge builds a registration's template inside its first caller (internal/hubforge/template.go, templateFor). The pre-Parallel setups of the other parallel tests run before the parallel tests are released and fall in neither bound, so D1's measured package figure, not the two bounds, holds the 12 s.' In D1 after decision-record.md:50 ('A flow over that bound splits into parallel flows, each over its own template copy.'), add: 'A split flow's alone figure still holds its registration's build, since the first copier builds it; a flow above 6 s alone for its template build shrinks its registration instead of splitting.' Unverified: how long any registration's build takes alone, since no call in the record measures one."
---

### [BLOCKING] D6 places template builds and pre-Parallel setup outside bounds that measure them

**Location:** `_lym/discussion/decision-record.md:175`

**Issue:** The sentence was added with the serial-sum bound of the round-2 fix.
D1's 6 s flow bound and D6's 1 s and 6 s serial bounds all read a test's `--- PASS` line.
Go 1.26.8's `T.Parallel` adds the elapsed time before the pause to the test's duration ("Record the elapsed time thus far"), so a parallel test's line includes its setup.
`hubforge.templateFor` builds a registration's template on first use and blocks its caller until the build ends, so the build lands on the first copier's line.
D4 gives each queue flow its own registration, so each flow alone carries its whole template build within the 6 s it must meet;
splitting into flows over copies of the same registration leaves the build on whichever copier runs first.
The record's claim that these costs fall outside both bounds is false, and a plan written from it would budget the 6 s without them.
The conclusion of the sentence, that the measured package figure holds the 12 s, stays true.

## Rejected

- The load rule reads the load average only at a call's start, so another hub's gate run that starts mid-call goes unseen. This is a gap, but it is not BLOCKING, and an incremental round raises only BLOCKING findings.
- D1's rationale and D6 state go's test-ordering and `t.Setenv` behaviour without a pin. I checked both against go1.26.8's `src/testing/testing.go` and found them true: paused parallel tests are released only after the parent's function returns, `Setenv` panics through `checkParallel`, and a serial parent's line leaves out its parallel rows. The missing pin is not BLOCKING.
- D6 says a `t.Setenv` step "stays a serial top-level test of its own", then lets such steps share one serial test. The wording is loose, but the sharing rule in the next line settles what it means. Not BLOCKING.
- The record cites `internal/gatecli/run.go:866` and the focus cites `:865`. Line 866 is the `gateslot.WriteRunRecord` call, so the record is correct.
