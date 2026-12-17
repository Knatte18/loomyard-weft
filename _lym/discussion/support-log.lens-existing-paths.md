```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced the code paths that already read or reset each piece of state the decisions change: cost baselines, the file-length ratchet, fixture cleanup, templates and the builder cap.

**Findings**

1. **MEDIUM — D2 (fixture pusher): the fix covers one family, but the leak depends on timing and the package's length.**
   - The await family has no `waitForFixtureProcessesToExit` cleanup. That helper lives in `smoke_helpers_test.go`, and `aheadawait_integration_test.go` never calls it.
   - The leftover `lym loom pusher --worktree …/_bolt --board` was started by the verbs under test, through their board and landing writes, not by the fixture.
   - The latest full tier1 package run passed. So the leak shows only when the package ends before that pusher exits.
   - D3 to D7 make the package much shorter. Any family whose verbs start a Bolt pusher (records, reads, landing, queue) can then leave one at package end, and tmuxkit will fail the whole package.
   - D2 should end the pusher in the shared copy or cleanup step that every hub-template copy goes through, not only in the await fixture. Its acceptance check should run each family alone, not just `TestAwait_`.
   - The phrase "as the other fixtures do" misreads the code: the families do not share such a cleanup.

2. **MEDIUM — D5, D6 and Open risks: the file-length ratchet and the parallel loom tasks.**
   - `cmd/lym/filelength_test.go` requires each listed file's entry to equal its line count ("lower the entry to N"). A listed file may only shrink.
   - D5 and D6 lower the entries for `wiring.go`, `landingdeps.go` and `decision.go`.
   - `run-machinery-core` adds about 110 lines in `internal/loomcli`, `wiring.go` among them, and `autonomy-two-levels` adds about 50.
   - Whichever lands second hits a ratchet conflict. If the growth lands after D, `wiring.go` is over its entry and the ratchet refuses it, because it may only shrink.
   - The open risk names the file overlap but not this hard failure. The record should either make D depend on those tasks or state that the later lander moves code out to fit.

3. **LOW — D10: cost baselines meet other tasks that touch `internal/loomcli`.**
   - Once B to F lower the package baselines, any other task that touches `internal/loomcli` and adds a test, such as `run-machinery-core`, is judged against the lowered baseline. It fails unless it states `lym gate baseline raise`.
   - D10's "no task states a raise" binds only the seven tasks. This is expected ratchet behaviour, but the record does not mention it for the parallel loom work.

4. **LOW — D10: the tier2 sleep bar sits below today's latest measurement.**
   - `lym gate report` shows tier2 latest at sleep 19 (measured 14:26) against a baseline of 16. D10 sets "at most 16" while D7 leaves the tier2 tests unchanged.
   - Sleep is sampled, and the ratchet allows a floor that grows with the square root of the baseline. A hard "at most 16" bar can fail on noise with no change at all.
   - Stating "no rise past the ratchet's allowance over 16" would match how the gate judges it.

5. **LOW — D10: tier1 has no baseline today.**
   - `package_costs` for loomcli tier1 holds only a `latest` value. Under PATTERN-test-speed, tier1 is judged against tier2's baseline until a finalize landing sets one.
   - "Each task's landing lowers the baselines its change beats" means, for tier1, that the first landing sets the baseline. That is consistent, but the record does not say it.

**Paths traced**

- D1: depends_on on export_test and builderbudget, A then B–F in parallel. Survives.
- D2: template registrations and `hubforge.templateFor` (keys are local to loomcli), the tier2 driver templates and `verbsStubProviderRegistration`. Survives. Fixture cleanup against the verb-started Bolt pusher and tmuxkit's leftover check: breaks, see finding 1.
- D3: `finalizeguard.go` and `settledguard.go` refusals called from goto and resume. Survives if the text is kept, as the Constraints require.
- D4: `internal/runpusher` rows and `landingparentpush.go`. Survives.
- D5 and D6: the file-length ratchet against `run-machinery-core` and `autonomy-two-levels` edits. Breaks, see finding 2.
- D7: pusher and pre-push verdicts against the background pusher process. Survives; behaviour unchanged.
- D8: gitrepo pinned list. Survives; nothing changes.
- D9: tier0 tests stay. Survives.
- D10: the filtered measurement runs left tier1 `latest` untouched (19,376 from 13:38), so the measurements did not pollute `package_costs`. Survives. The ratchet against other tasks: finding 3. The tier2 sleep bar: finding 4. The tier1 baseline: finding 5.
- D11: PATTERN.md is written only by G. Survives.

**Tool calls**

- `lym gate report` loomcli rows: to check whether the filtered gate runs changed `package_costs` and to see tier2's latest sleep. My context held only the earlier report.
- `cmd/lym/filelength_test.go` ratchet rule: to see whether a shrinking file must lower its entry exactly. My context held only the entry values.
- grep of `aheadawait_integration_test.go` and `waitForFixtureProcessesToExit`: to see whether the await fixture has the pusher cleanup that D2 says "the other fixtures" have.
