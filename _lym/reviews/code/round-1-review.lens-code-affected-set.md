```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. I traced everything outside the diff's lines that reads, calls, asserts or documents what the diff changes.

**Affected set per change:**

- **`runfsm.Parked`, `ReasonParked`, `Aside.Park` and the new `ParkedAt` field.** Every `runfsm.Judge` caller:
  - Batten's `hubRunVerdict` (aside threaded in): covered.
  - loomcli's `hubRunVerdict` and `refuseByAct` (aside threaded in): covered.
  - Batten cancel's `cancelAside` (`cancelcmd.go:510`): **not covered**.
  - tendercli's `resumeAside` (`runintents.go:36`): **not covered**, see the decision finding.
  - The overview's verdict (`overview.go:245`) switches only on push-owed and code-tip reasons, so Parked falls through harmlessly: covered.
  - The dobby run view (`dobbyreads.go:330`) feeds `planPass`. `planPass` returns no pass when the answer is not act, `runLabel` reads "parked at <row>", `watchStop` does not count Parked as a stop, and `liftResumable` refuses it. All consistent with D6's "dobby skips it": covered.
  - Tests: `TestAct`, `TestDerive`, `TestReadRun` and the pausehold and ownercheck rows: covered.
  - Docs: `runfsm/doc.go` and `pattern/PATTERN-run-fsm.md` are updated: covered.
- **`ReadRun` reads the park mark.** `pairteardown/doc.go`'s "Run FSM inputs" section does not mention the park read: LOW gap (finding 4). `ReadRun`'s own doc is generic enough: covered.
- **`fabricengine.OriginRunRecordsFile`.** The `originreads.go` file header is updated and `TestOriginRunReads` adds a row: covered.
- **`shedengine.GotoRequest.AdmitRunning` and `Goto`'s new behaviour.** The `Goto` doc comment is updated. `shedengine/doc.go:37` still says "Goto refuses a running run" and lists only Guard and Admitted as the recipe's hooks: **not covered**.
- **`shedverbs.Spec.GotoAdmitRunning`.** `RunGoto`'s doc is updated. `shedverbs/doc.go:17-18` lists `Spec.GotoGuard` and `Spec.GotoAdmitted` only: **not covered**.
- **`gotoAdmitted` clears the park mark.** The `gotoresume.go` header is updated and `TestParkedGoto_OverRealHub` covers it: covered.
- **`hubRunVerdict` and `judgeAfterCodeTipFetch` now take an aside (battencli).** Their only callers are `armAt` and `arm_runverdict_test.go`, both updated: covered.
- **loomcli's `runVerdict` seam now takes an aside.** `refuseByAct`, `resume_test.go` and `ownercheck_test.go` are updated: covered.
- **`childStartArgs(bool)`.** The `wire.go` caller and `TestChildStartArgs` are updated. The old test's assertion survives as its `DoNotWaitForThePark` row, so nothing was loosened: covered.
- **`refuseContinuePass` refactored into `dobbyRunOf` and `UndrivenReason`.** The `--continue-pass` message is unchanged, so its existing tests still assert it: covered.
- **The `--resume-parked` flag (`shedrun.ResumeParkedFlag`).** `dobbyengine/loop.go:109` (the SpawnPass doc) and `beamcli/dobbydeps.go:1270` pass only `--continue-pass` and `--no-reopen`. The Goal assigns passing the new flag from `spawnPass` to the separate dobby-parked-runs work, so nothing is forced here: covered.
- **`cancelDeps.ClearParkMark`.** The `hubCancelDeps` wiring and the `TestCancelRun` rows are added: covered. Discard runs inside cancel `--remove`, which clears the mark before removal: covered.
- **`lockHeldAt` extraction in `resume.go`.** It changes no behaviour of `runLockHeld` or `driverLockHeld`: covered.
- **The repository's rules.**
  - PATTERN-cli-cobra: loomcli already imported battencli before this diff (`pawlwiring.go`, `projectrecord.go`), so the import adds no new edge.
  - PATTERN-refusal-way-forward: the new loom and shed refusals (admission undecidable, failed clear, undriven `--resume-parked` start) each have a reaching test.
  - The directive declares no PATTERN changes, so there is nothing to check landed.
  - Commit messages: no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and none is needed.
- **Specs, stencils and contracts.** A search of `contracts/` and `plugins/` found no list of run states, no goto running-run rule and no hidden batten flags that the diff makes stale. The `docs/research` hits are dated measurement and research reports, which are exempt.

**Findings**

1. **BLOCKING · design** · `internal/battencli/cancelcmd.go:510`
   `cancelAside` does not set `Park` aside, so `lym batten cancel` of a parked run is refused under the parked reason. That refusal's own way forward is `lym batten cancel <slug>`, so the operator is sent in a loop. D6 says the cancel sets Park aside, and `cancelVerdict`'s doc promises "only a landed run, and a run another machine owns, are refused".
   - Evidence: `cancelcmd.go:507-517` (the aside with no Park; the verdict from `Judge`).
   - Evidence: `cancel.go:350-355` (`verdict.Refusal` returned as the cancel's error).
   - Evidence: `runfsm/act.go` (diff) maps `ReasonParked` to `ParkedWayForward`, which names `lym batten cancel %s`.
   - The `TestCancelRun` rows fake `Verdict` and the `ClearParkMark` seam, so no test reaches a real parked verdict through cancel.

2. **MEDIUM · decision** · `internal/tendercli/runintents.go:36`
   `lym tender resume` of a parked run that a pause intent holds sets the pause aside, reads Parked and refuses with the parked way forward. The pause intent therefore cannot be lifted while the run is parked, and the way forward's "wait for the owner machine's dobby" never happens while the pause covers the run. Only goto or cancel get out.
   D6's list of verbs that set Park aside excludes tender resume, so whether it should is the parent's call.
   - Evidence: `runintents.go:36` and `:64`.
   - Evidence: `tenderengine/resume.go:135-137` (only the terminal reason is exempt).

3. **LOW · consistency** · `internal/shedengine/doc.go:37`
   The package doc still says "Goto refuses a running run", and its hook list names only `GotoRequest.Guard` and `Admitted`. The diff adds `AdmitRunning`, which lets the recipe admit a running run.
   - Evidence: `shedengine/doc.go:31-46`.
   - Evidence: `goto.go` (diff), the `AdmitRunning` field.

4. **LOW · consistency** · `internal/shedverbs/doc.go:17`
   The package doc lists `Spec.GotoGuard` and `Spec.GotoAdmitted` but not the new `Spec.GotoAdmitRunning`.
   - Evidence: `shedverbs/doc.go:17-18`.
   - Evidence: `spec.go` (diff).

5. **LOW · consistency** · `internal/pairteardown/doc.go:116`
   The "Run FSM inputs" section does not say that `ReadRun` now reads the park mark: at the pair's committed HEAD here, or at origin's records tip otherwise. Nor does the package doc mention the new park-mark reader and writer (`CommittedParkMark` and `ClearParkMark` in `parkmark.go`), a responsibility outside "the one sequence that ends a pair".
   - Evidence: `pairteardown/doc.go:1-6` and `:116-122`.
   - Evidence: `parkmark.go` (diff).

**Tool calls**

1. grep of `contracts`, `docs` and `plugins` for run-state lists, the hidden flags and the goto running-run rule: the manifest held no spec or doc search.
2. grep of the package docs for goto wording and of other references to `continue-pass`, `runAside` and `childStartArgs`: needed to find the affected docs and callers.
3. Read of `shedengine/doc.go:28-48`, the `goto` lines of `shedverbs/doc.go`, and the `runfsm.State` callers: needed to confirm the stale doc text.
4. Read of the `ReadRun` doc in `runread.go` and the `pairteardown/doc.go` matches: needed to check whether ReadRun's documentation covers the park read.
5. Read of the `pairteardown/doc.go` header and its "Run FSM inputs" section: needed to confirm the package doc leaves out the park-mark read and clear.
