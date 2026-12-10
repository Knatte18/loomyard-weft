```yaml
lens: bound-breaker
outcome: reported
```

Task: bound-breaker lens. I attacked each claim and bound in the decision record.

**Claims attacked**

- **D4, "the fourteen `TestFinalizeQueue_*` tests and the two `TestFinalize_IndexRow*` tests" (sixteen in all): broken.** There are 12 `TestFinalizeQueue_*` tests and 2 index-row tests, 14 in all.
- **D5, split flows share no push backoff because `HostOf` gives an empty host: held.** The unreachable-origin step points origin at a local missing path (`parentpush_integration_test.go:341`). `gitexec.remoteHost` → `hostwait.HostOf` returns empty for it, and `awaitHost` returns ungated for an empty host (`internal/gitexec/hostgate.go:66`, `:127-129`).
- **D1, an overlapped call is detected from "the hub's gate run records… as the study read them": broken.**
- **D1, `-count=1` reaches the changed tests against a cached result: held.** It is in the command, and the `-v` `--- PASS` lines show the tests ran.
- **D1, git processes from `GIT_TRACE2_EVENT`, "as the study's B02 call did": held.** The study's Method shows `lym gate test` passed the variable through.
- **D6, "The fold cuts no step" together with "No serial top-level test runs longer than 1 s alone": broken.**
- **D7 acceptance, "no test seeds stencils outside the per-binary cache": broken.**
- **D7, "Every hub a tier1 or tier2 test uses is a copy of a registered template": held.** The one tier1 stencil test that builds no hub (`stencilpins_integration_test.go:30-37`, a temp dir with `git init`) uses no hub.
- **D8, counts call sites as `builderbudget_test.go` does: held.** That test parses the AST and counts call sites, not calls at run time (`internal/fabricengine/builderbudget_test.go:35-68`).
- **D8 rationale, "since the 2026-12-07 cuts… 9 tier1 tests and 21 builder calls": held.** `83b144d63` is dated 2026-12-07, and the study gives those figures "since `83b144d63`".
- **D3, `internal/loomcore` imports only the standard library: held.** Its non-test files import `errors`, `fmt`, `os` and `slices`.
- **Constraints, no `internal/landingshed` test runs a queued Finalize over real git: held.** `finalize_integration_test.go` shows no queue use.
- **D4, the two I/O failures have "no decision to extract": held as a claim.** But the failed-removal phase pins state preservation; see finding 4.

**Findings**

1. **MEDIUM · consistency** · `decision-record.md` D4, its "Every other phase of the sixteen tests" line and the D2/D3/D4 acceptance bullet.
   D4 counts "fourteen `TestFinalizeQueue_*`" plus two index-row tests, sixteen in all. The package holds 12 plus 2, 14 in all.
   The acceptance criterion's "sixteen queue and index-row tests" sets a phase-mapping check over tests that do not exist.
   Evidence: the `func TestFinalize*` declarations in `internal/loomcli/finalize_queue_{batch,bisect,integration,landing}_test.go`. The study's table, report.md under "internal/loomcli" / "Where the time goes", reads "The fourteen `TestFinalizeQueue_*` and `TestFinalize_IndexRow*` tests".

2. **MEDIUM · design** · `decision-record.md` D6, "No serial top-level test runs longer than 1 s alone", and the fold into one broad test per family.
   Counterexample: the hub-events and notices family folds `hubevents_integration_test.go` and `notifystamp_integration_test.go`, and the pusher family holds `pusher_integration_test.go` and `prepush_skip_integration_test.go`. All four call `t.Setenv`.
   Go's `t.Setenv` panics in a test that has called `t.Parallel`, or whose parent has. So a family test that keeps a `t.Setenv` step must itself be serial, and its summed steps then run serially.
   The bound and "the fold cuts no step" cannot both hold unless the variables reach the steps another way. The support log (Turn 5, existing-paths 1) says most of these variables are read in process, and it leaves that mechanism to Plan.
   That is a fact the design rests on, left for later.
   Evidence: the `t.Setenv` counts per file in `internal/loomcli`; `support-log.md` Turn 5, existing-paths 1.

3. **MEDIUM · design** · `decision-record.md` D1, "A call counts only when the hub's gate run records show no other gate run overlapping its span".
   Counterexample: another hub on the same machine, or a bare `go test`, runs a whole-tree tier2 run beside the call. This hub's gate run records do not show it, so the call counts though it ran under the kind of load the study found raised figures by up to 2.4 times.
   The record also leaves the source of a run's end time unstated. `lym gate report` gives each call's start and test counts but no end, and the record points only to "as the study read them".
   The guard does not reach what it is meant to exclude, and its method is left for Plan.
   Evidence: `lym gate report --help` ("reads this machine's tier run records, from the board's gate run directory inside a hub…"; "calls gives each gate call's slug, gate key, start and test counts"); report.md Method, "Other gate runs" bullet.

4. **LOW · design** · `decision-record.md` D4, the accepted loss of "the two I/O failures, which no test then holds".
   The failed-entry-removal phase asserts the queue entry stays after a failed removal ("the entry is gone; want it left by the failed removal"). That guards the landing queue's state, and with the cut no test at any tier holds it.
   Per the rubric, a case that guards run state may raise a finding, never BLOCKING.
   Evidence: `internal/loomcli/finalize_queue_integration_test.go:1090-1094`.

5. **LOW · consistency** · `decision-record.md` D7 acceptance criterion, "no test seeds stencils outside the per-binary cache".
   Its scope is every test, but D7 and the Scope cover tier1 and tier2 hubs.
   Tier0 tests seed directly: `start_driver_test.go:122-123` and `:324-325` call `stencilkit.SeedInto` and `SeedEngineBlockCopies(t, stencilsDir, "fake")`, `halt_test.go:58` and `gatefixer_test.go:51` do the same, and `stencilpins_integration_test.go:32` changes a seeded stencil on purpose.
   The cache in `hubfixture_helper_test.go:121-146` holds only what `SeedInto` writes, not the engine block copies. As worded, the criterion fails on tests D7 never meant to touch.
   Evidence: the `stencilkit.Seed*` sites and `seedStencilCopies` in `internal/loomcli`.

**Tool calls**

1. `grep` for `hostwait`/`HostOf` in `internal/runpusher` and `internal/loomcli` non-test code: the manifest held `HostOf` but none of its callers.
2. `stencilpins_integration_test.go` head and the queue mentions in `landingshed/finalize_integration_test.go`: needed to test the D7 criterion and the "no queued Finalize over real git" claim.
3. `grep` for production importers of `internal/hostwait`: needed to find the path one hop past `HostOf`.
4. `internal/gitexec/hostgate.go` lines 30-140: needed to confirm that an empty host from `remoteHost` leaves the call ungated.
5. `grep` in `parentpush_integration_test.go` for how origin is made unreachable: needed to build a concrete input for D5's claim.
6. `git log` of `83b144d63`: needed its date to check D8's "since the 2026-12-07 cuts".

I created no throwaway repository.
