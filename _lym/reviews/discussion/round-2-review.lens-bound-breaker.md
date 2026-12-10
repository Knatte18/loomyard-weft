```yaml
lens: bound-breaker
outcome: reported
```

bound-breaker lens: I attacked the round-2 discussion record's bounds and claims about existing code.

**Claims attacked**
- D1, the 12 s median against the 6 s per-flow bound and D6's 1 s serial bound: **broken** (F-BB1).
- D1's rationale "wall time is bounded below by its longest test": **broken**. The serial sum adds to it (F-BB1).
- D1's overlap rule, which reads the tier run records and compares start and end: **broken** for a run still going when the records are read (F-BB2).
- D1's load rule, the 1-minute load at the call's start against `nproc`: held as a stated bound. It is blind to a run that starts mid-call, and the record admits that.
- D1's `-run` alone calls: held, though weakly. No overlap or load rule covers them, but load only makes a test read slower, so the worst case is a split that wasn't needed.
- D1's `GIT_TRACE2_EVENT` trace "as the study's B02 call did": held. The repo already traces fixture git apart through `GIT_TRACE2_ENV_VARS` (`internal/gitkit/gitkit_test.go:353-354`, `internal/fabricengine/broadrig_test.go:44-45`).
- D2's four critical kinds, each mapped to a kept step: held by paraphrase. D5 names `ALandingOnOriginWithItsDoneWriteFailedIsNotPushedBehindOrigin` (`parentpush_integration_test.go:699`).
- D3, `internal/loomcore` imports only the standard library: held. `go list` gives `fmt slices`.
- D5, `HostOf` returns no host for a local path, a file URL or loopback, and an empty host never waits: held (`internal/hostwait/hostwait.go:85,122,155,183-205`).
- D6, `t.Setenv` panics under a test or ancestor that called `t.Parallel`: held. `TestWiredCommitStatus_FinishedRunEntry` sets the variable on a serial parent and its rows go parallel under it, which Go allows (`commitstatus_integration_test.go:21-26`).
- D6's list of files whose tier1 tests call `t.Setenv`: held. The ten files match the grep. The only other tier1 caller is `TestFinalizeQueue_AFlakyBatchGateLandsTheBatchWithNoFlakySection`, which D4 cuts.
- D6, "Serial steps are never folded together: the package pays their sum either way": **broken** (F-BB3).
- D7, "each registration is built once per binary whether one test copies it or many": held. The template is built on its first copy, through `sync.Once` (`internal/hubforge/doc.go:14`, `hub.go:31`).
- D8, D9, D10 and D11: nothing found that breaks them under this lens.

**Findings**

F-BB1 — MEDIUM, design, `_lym/discussion/decision-record.md:162` (D6's serial bound; D1 at :40-46)
- Summary: D6's 1 s bound per serial test and D1's 6 s bound per flow do not add up to D1's 12 s package median, and nothing bounds the serial tests' sum.
- Evidence: Go runs every top-level serial test to completion before any paused parallel test resumes, so their times add straight onto the wall time.
- Today there are 12 serial tier1 top-level tests, 11 once D4 cuts the flaky-gate test. That is the awk listing over `internal/loomcli/*_test.go`: arrasrecord, circling, two in discussionrecord, entrylabels, hubevents, notifystamp, prepush_skip, prreview_mail, pusher, stencilpins.
- Counterexample: 11 serial tests at 0.9 s each is 9.9 s, plus one parallel flow at 5.9 s alone, gives about 15.8 s. Every per-test bound passes and D1's 12 s fails.
- D1's rationale (:51) names only the longest test as the lower bound.
- The open risk at :242-244 hands the over-bound case downstream as a halt instead of settling it.
- Fix: state a bound on the serial tests' summed time inside the 12 s, and say which bound gives when they conflict. Or measure the serial tests from Turn 3's per-test lines now and record the figures.

F-BB2 — LOW, design, `_lym/discussion/decision-record.md:35`
- Summary: the overlap rule cannot see a gate run still in progress when the records are read.
- Evidence: `gatecli/run.go:866` writes a tier run record only through `gateslot.WriteRunRecord`, once the run ends, with its start and end (`runlog.go:236-262`). No record exists while a run is live.
- Counterexample: another worktree of this hub starts a 50 s tier2 run 2 s before a 12 s call. The overlap is read when the call ends, finds no record, and the call counts. The 1-minute load at the call's start has barely moved, so the load rule misses it too.
- Fix: read the records for the overlap only once no gate slot is held, or again after the longest tier timeout. Unverified: which verb lists live slot holders.

F-BB3 — LOW, consistency, `_lym/discussion/decision-record.md:155`
- Summary: "the package pays their sum either way" is false where two serial steps could share one hub copy.
- Evidence: a fold into one serial test pays one hub copy and its stencil setup in place of one per test. Each `t.Setenv` test now builds or copies its own hub, as the separate test functions in hubevents, notifystamp and the two in discussionrecord do.
- Fix: drop that clause, or state that serial tests over the same hub shape share one copy.

Throwaway repositories: none created.

Tool calls:
1. `hostwait` empty-host checks, `hubforge` build-once wording, `go list` imports of `internal/loomcore`: the context held only `HostOf`'s body, and nothing of `hubforge` or `loomcore`.
2. `GIT_TRACE2` uses and `gateslot/runlog.go` symbols: to check whether the trace env reaches the tests, and when a run record is written. Neither was in context.
3. `WriteRunRecord`'s caller and body, and `hubforge`'s once-per-key build: to confirm a record is written only at the run's end, and when a template gets built.
