```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced what each decision changes against the code that already reads or writes the same state.

**MEDIUM: D6's rule for serial tests can't be applied to most of the variables the tests set.**
D6 says a serial test that sets an environment variable "passes it to the process it starts instead". But most `t.Setenv` calls in the package set variables that code in the test process reads itself:
- `BOARD_SKIP_GIT` (`entrylabels`, `discussionrecord`, `commitstatus`, `landingdeps_markdone`), which `internal/hubevents/record.go` and `fabricengine` read in process.
- `FABRIC_SKIP_GIT` and `FABRIC_SKIP_PUSH` (`prepush_skip`).
- `agentname.StrandNameEnv` (`hubevents`, `notifystamp`, `prreview_mail`, `arrasrecord`).
- `PATH` set to a stand-in `lym` (`TestFinalizeQueue_AFlakyBatchGateLandsTheBatchWithNoFlakySection`).

No started process receives these variables, so the rule can't be met for them, and the 1 s serial bound in D6 has no stated way to be met. The fix is to state the bound alone, or name the mechanism: short serial steps, or a seam the module under test fills itself.

**MEDIUM: D10 contradicts the preamble as it stands.**
The report's preamble already says `status: acted-on`, and its outcome says "ranks 3, 6 and 7 are open". D10 says the status "becomes `acted-on` only when every rank is acted on or declined". Applied to the file as it is, that either flips the status back to `open` or contradicts itself. `cmd/lym/researchpreamble_test.go` checks the status against the index entry's opening word, so a flip would also have to change `docs/research/README.md`'s entry. `ts-cmdlym-one-parse` writes the same preamble at Finalize. The fix is to say D10 adds rank 3 to the outcome over whatever has landed, and keeps whatever status is there by then.

**LOW: D7's stencil cache misses the path the queue tests use.**
`newQueueHub` seeds with `stencilkit.Seed(t)`, which runs a full `stencilstore.Reconcile` per hub. It does not go through `seedStencilCopies`. D7 still works if the plan reroutes `newQueueHub` through the cache. A byte copy of the reconcile output matches what `SeedInto` writes, so the result is the same. The record doesn't say that `stencilkit.Seed` is the path being replaced.

**LOW: D5's parallel split is unchecked against machine-wide push backoff.**
`549548d92` made push backoff per host and machine-wide. If parallel parent-push flows over an origin that can't be reached share that host state, the split could couple them. I couldn't confirm whether the tests isolate it within my call budget. The record should state that each flow's unreachable origin is its own host, or that the backoff state is per test.

Decision by decision:
- **D1**: the trace call survives. The study's B02 counted processes through `lym gate test` under `gitkit.HermeticGitEnv`, and `GIT_TRACE2_EVENT` is not a variable lym owns. The `lym gate status` precondition reads live slot state, as it should.
- **D2, D4**: survive. The serial flaky-gate test is among D4's cuts, so its `PATH` stand-in leaves with it. The kept steps (parent moved, member conflict, index row resume) need parent commits or template runs, not runs added through fabric.
- **D3**: survives. `internal/loomcore` is standard library only, and the extracted functions keep their callers.
- **D5**: survives, apart from the unverified backoff coupling above.
- **D6**: breaks, as above.
- **D7**: survives, with the cache gap above.
- **D8**: survives. `TestMain`'s `gitkit.HermeticGitEnv` and the registration `Build` functions count as call sites, so the cap counts them too.
- **D9**: survives.
- **D10**: breaks, as above.
- **D11**: survives. The tasks run in order over the shared support files.

Calls made:
1. Grepped `t.Setenv` across the package's tests and stencil seeding in the queue tests: my context lacked which variables the serial tests set and how `newQueueHub` seeds stencils.
2. Read `stencilkit`'s `Seed`/`SeedInto`, `seedStencilCopies`, and the production readers of `BOARD_SKIP_GIT`/`FABRIC_SKIP_PUSH`: needed to know whether those variables are read in process or by a child.
3. Read the flaky-gate test's `PATH` stand-in: needed to know whether D4 keeps a serial test.
4. Grepped for the machine-wide backoff and whether the parent push test isolates it: needed for the D5 split. It didn't settle the question.
