---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    carries: F2
    location: _lym/discussion/decision-record.md:99
    summary: "D4 says a plain `fakeEngine` holds no opt-in capability but `ForkAuditor` and that every capability wrapper embeds `fakeEngine`; the fake also implements `SetupScreenGuide` and `InterruptGuard`, so no wrapper D4 admits can make those three absent, and the absent-capability branches the tests reach today through types embedding the `Engine` interface lose their only route"
    fix: "In D4's root-package bullet (decision-record.md:96-99), replace the sentence from `Capabilities stay opt-in by type` to `which it holds today.` with: Capabilities stay opt-in by type, since production detects each by a type assertion on the engine. A plain `fakeEngine` holds `ForkAuditor`, `SetupScreenGuide` and `InterruptGuard`. The rig holds one wrapper type per capability set the tests need that adds a capability, embedding `fakeEngine`, and one hider type per capability set a test needs absent, embedding only the `Engine` interface over a `fakeEngine`, so the branches for a missing fork audit, running-turn reading and setup guide stay reachable. Evidence: fakes_test.go:450 (`SetupWayForward`, the whole of `SetupScreenGuide` at engine.go:176-179), fakes_test.go:460 and :462 (`RunningTurn`, `InterruptSettle`, the whole of `InterruptGuard` at engine.go:602-608), fakes_test.go:504 and :511 (`ForkAuditor`). The absent branches are wait.go:2067 (the audited `finalize [Errorf]` refusal of a fork-authorized done run with no fork audit), interruptguard.go:34-36 and startupsetup.go:57. Today they are reached by `auditHidden struct{ Engine }` (wait_test.go:1326), `backgroundWakeEngine struct{ Engine }` (hold_test.go:61) and the `Engine`-embedding types at session_test.go:604 and :614. The D4 Review bullet at decision-record.md:241 already confines such types to the rig files and needs no change."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    carries: F1
    location: _lym/discussion/decision-record.md:180
    summary: "D7 reads the run's own before and after tier1 costs from `package_costs`' `latest` entry, but names no host and no pass condition, and takes the `calls` test counts as proof the tier ran; a farm-placed call reruns host-skipped tests apart from its package costs, a failed package records no cost so `latest` falls back to an earlier card run, and a `calls` row sums every record of the call, guard steps included, with no tier or package"
    fix: "In D7 (decision-record.md:180-182), state that the before and the after call are each `lym gate test --tier 1 --no-carry --host local` over the four packages, and that a call counts as a measurement only when it passed with no failed package. Replace the sentence `Each call's test counts in the report's calls show that the tier ran.` with: The evidence that the tier ran over the four packages is the call's `tier_runs` entries in `lym gate report --slug test-cut-shuttle`, each with the call's `call_id`, `tier: 1` and host, and each package's `latest` entry measured at that run's start. Make the same change in the Review: D7 bullet (decision-record.md:251-252), naming the `tier_runs` entries in place of the test counts from `calls`, and add `--host local` to the plan-writer note at decision-record.md:259. Evidence: `lym gate test --help` lists `--host` with the values auto, local, farm and farm-first, and `lym config gate --print` sets `farm: true` on tier1; ratchet.go:223-226 keeps a package's cost only when it was measured, did not fail and printed a cost line; report.go:339-358 sums a call's counts over all its records, and report.go:419-441 gives each `tier_runs` entry its call id, tier, scope form, guard-step flag and host; `pattern/PATTERN-test-speed.md:381` counts no run that skipped tests for what the host lacks as a whole-package measurement. Unverified: that a farm run's locally rerun host-skipped tests stay out of the record's `PackageCosts`; the handler read only farmroute.go:841, which records `SkippedRerun` counts, and the bound-breaker lens read farmroute.go:790-845."
prior:
  - id: F1
    status: open
    answer: "The tier1 source is settled: `latest` is filled per package and tier from the newest kept record (report.go:328-333), and a filterless package-target call records costs (ratchet.go:81-82, :219-233). What stays open is whether the read entry is the run's own whole-package cost; carried as F2."
  - id: F2
    status: open
    answer: "The fix added opt-in wrappers embedding `fakeEngine` and a false claim that the plain fake holds only `ForkAuditor`; absent-capability branches remain unreachable. Carried as F1."
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
---

### [MEDIUM] D4's rig cannot make a capability absent

**Location:** `_lym/discussion/decision-record.md:99`

**Issue:** D4 says capabilities stay opt-in by wrapper types that embed `fakeEngine`, and that the plain fake holds only `ForkAuditor`.
The plain fake also implements `SetupScreenGuide` (`fakes_test.go:450`) and `InterruptGuard` (`fakes_test.go:460`, `:462`).
Every type that embeds it therefore holds all three, so none can reach a missing-capability branch:
the refusal at `wait.go:2067` to finish a fork-authorized done run with no fork audit, the refusal at `interruptguard.go:34-36`, and the guide-less error at `startupsetup.go:57`.
Today those branches are reached by types that embed the `Engine` interface, such as `auditHidden` at `wait_test.go:1326`, and D4 admits no such type.
All four lenses raised this.
The bound-breaker lens rated it BLOCKING; as a carry of the prior F2 it keeps that finding's MEDIUM.

### [MEDIUM] D7's measuring calls can read a cost that is not the run's own whole-package cost

**Location:** `_lym/discussion/decision-record.md:180`

**Issue:** The `latest` source is sound for one passing local call (`report.go:328-333`, `ratchet.go:81-82`, `:219-233`).
D7 leaves three gaps.
First, tier1 may be placed on the farm, where host-skipped tests rerun apart from the record's costs, so the before and after calls may measure different test sets.
Second, a package that fails records no cost, so a read right after such a call returns an earlier card run's cost.
Third, the `calls` counts D7 names as proof that the tier ran sum every record of the call, guard steps included, and name no tier.
This merges the bound-breaker lens's host and failed-package findings and the walkthrough lens's evidence finding.

## Rejected

- Walkthrough, MEDIUM: the D2 usage-limit mapping cannot take the switch error and relaunch answer as facts before the switch runs. This is a new non-BLOCKING finding in an incremental round. D2 also leaves the loop its reads and effects and has it act on the decision value, so the plan can call the mapping after the switch, or split it in two, within D2 as written.
- Bound-breaker, LOW: "`attach_asking_test.go` table-tests the former" overstates that table's coverage. This is a new finding below BLOCKING. D6's first Deleted bullet already turns an uncovered case into a row of the kept test.
- Bound-breaker, BLOCKING severity on the D4 finding: lowered to MEDIUM, since it carries the prior F2 and a carried finding keeps or lowers its severity.
