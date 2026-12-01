```yaml
lens: code-affected-set
outcome: reported
```

Task: review the code-affected-set lens. For each changed symbol, output and behaviour, I list everything that reads or describes it, then the findings.

**Per change, the affected set and whether it is covered**

1. **New Stuck cause `gate-parent` (`shedengine.StuckGateParent`).**
   - `sheddriver/driverules.go` `decideDrive`: covered.
   - `stopidentity.go` `classOf`: covered.
   - `lymClassOf`: correctly returns `""`.
   - `sheddriver/doc.go`: covered.
   - `stopclass.go` `ClassRunQuestion` doc: covered.
   - `contracts/specs/loom-status-spec.md:72`, which lists the `stuck_cause` values: **not covered**.
   - `pattern/PATTERN-shed-driver.md:21-23`: **not covered** (LOW).
2. **`MultiLLMProducer.ParentSettlesGates` and `gateStuckCause`.**
   - Chair and writer-seat paths in `multillm.go`: covered.
   - Type doc: covered.
   - `burlerfix.go:403` keeps `gate-attempts`; that producer is not a writer row, so this is consistent.
3. **Darn writer row passes `gateDrift`.**
   - `entries_darnwrite.go`: covered.
   - `contracts/recipes/darn-recipe.yaml` comment: covered.
   - `contracts/stencils/darn/darn-template-write.md:112` ("only the run's parent amends the expectation, at the Stuck that follows"): already agrees, covered.
   - `amend.go` `amendRows` holds `darnWriteRow` and admits only while blocked; the hand-back keeps the run blocked, so covered.
4. **`gateDrift` constant.** `resolvePlainGateClosure` switch: covered.
5. **`SpawnRequest.WaitDir`.**
   - Both callers, `driftcli/cli.go` and `loomcli/driftwiring.go`, pass the same `gateslot.WaitDir(anchor)` the child's `acquireSlot` writes to: covered.
   - `driftengine/doc.go`: covered.
   - `driftcli/doc.go` "Capture" section: still true, not stale.
6. **StartCapture's unbounded queued wait.**
   - `PATTERN-daemon-wakeups.md` list: covered.
   - `cmd/lym/daemonwakeups_test.go` file list: covered.
   - The same pattern's keep-warm cap rule: **not covered** (finding 1).
7. **Retry and end of a missed child.**
   - `runproc.EndRole` for `RoleCapture`: spawn.go is the only registrar, covered.
   - `startFailure` wording: no caller matches on the text (`childNoRecordError` is matched by type), covered.
8. **Judge, fragment and rubric wording for renamed or split tests.**
   - The three texts agree with each other.
   - The `carried_by` rule for a carrier in another file is kept.
   - The trailer is still required for a real loosening.
   - `burler-step-fix.md:134` includes the fragment.
   - `driftengine/doc.go` is updated.
   - All covered.
9. **Commit messages.**
   - No `Pattern-Departure:` trailers.
   - `Root-Cause:` on e40be4a and eb54e5d names the defect each diff removes.
   - No test assertion in the range is loosened, so no `Loosened-Check:` is needed.
   - Covered.
10. **Declared PATTERN changes.** The directive declares none, so nothing to land.

**Findings**

1. **BLOCKING, design.** `internal/driftengine/spawn.go` `awaitStart`, reached from `internal/driftcli/cli.go:204` `startMainCapture`.
   - `lym drift capture` is a verb agents run; startFailure's way forward tells the parent to run it.
   - It now blocks with no bound for as long as the capture child stays in the gate-slot queue.
   - PATTERN-daemon-wakeups requires that "a wait an agent blocks on takes its cap from the keep-warm resolver". The diff lists the loop as an unbounded wait but gives it no keep-warm cap.
   - Evidence: `pattern/PATTERN-daemon-wakeups.md` (opening line and the "Keep-warm cap" rule); spawn.go `awaitStart`, queued branch `window.Reset(queueWait)`; `driftcli/doc.go:9` ("capture … carry the operator audience").
2. **MEDIUM, consistency.** `contracts/specs/loom-status-spec.md:72`.
   - The status spec still says a Stuck entry carries `"stuck_cause": "gate-attempts" or "session-timeout"`.
   - The diff adds a third value, `"gate-parent"`, which status history now records and the driver reads.
   - Evidence: loom-status-spec.md:72; `internal/shedengine/producer.go:94-97`.
3. **LOW, consistency.** `pattern/PATTERN-shed-driver.md:21-23`.
   - The background still says a Stuck after a row's gate attempts ran out is settled by the rule table within the settlement bound.
   - A `gate-parent` Stuck is such a stop, yet it is now always handed back and classed `run-question`.
   - Evidence: PATTERN-shed-driver.md:21-23; `internal/sheddriver/driverules.go:313-314`.

Tool calls:
- grep of docs, specs and patterns for the start-window wording, run-question, gate-attempts, amend and carried_by: the manifest held none of those doc sites.
- Read of `PATTERN-shed-driver.md` lines 10-40, `driftcli/doc.go` lines 10-30, and a grep of the darn stencils: needed to judge the doc sites the first grep found.
- Read of `darn-template-write.md` lines 106-120: to check the writer stencil's amend wording against the new hand-back.

No throwaway repositories created.
