```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each behaviour the diff adds or changes, I looked for the test row that would fail if it broke.

**Behaviours and the tests that pin them**

1. **The row constant and its recipe edges (`Drift-Expect` → `Weave` → `Parent-Align`, reroute to `Plan-Burler-Review`).** Pinned by `internal/loomrecipe/shape_test.go` `wantProducerTable`, `progress_test.go` `TestRouting_ProgressAt` (tail edges and `Drift-Expect` OnDone), `recipe_test.go` `TestEntryNumbers` (`"Weave": 17`) and `TestRecipe_WebsterReroutesToPlanReview`. Covered.
2. **Interrupt policy handback for `Weave`.** Pinned by `internal/loomshed/interruptpolicy_test.go` row "weave handback", `loomcli/status_test.go` and `step_test.go` `HandbackRow`. Covered.
3. **The arbiter judging the `Weave` row first.** Pinned by `loomcli/drivewiring_test.go` `TestLoomArbiterSeam_JudgesFirst`. Covered.
4. **The drift fix route `lym loom goto --to Weave`, and the amend and defer rows.** Pinned by `driftengine/verify_test.go` fragments and `amend_test.go` `ABlockedWeave` and `ABlockedParentAlign`. Covered.
5. **The decision-replace refusal in the implementer span.** Pinned by `loomcli/decisionreplace_test.go` `AtAWeaveRow`, and the span by `loomrecipe/implementerspan_test.go`. Covered.
6. **Webster's way-forward texts ("re-step the Weave row").** Pinned by `websterengine/runlevel_test.go` `TestRun_MasterEndedEarly` and `verifygate_test.go`. Covered. The `auditengine.go` way-forward texts are static wording, so they are exempt.
7. **`boardengine.RunStatusShowing`, and `RunStatusProducer` on a three-field status.** Pinned by the new assertions in `boardengine/runlock_test.go:606-615`: the composed status, the producer `Weave`, and the empty-detail form. Covered.
8. **`IsRunStatus` on a three-field status.** No direct row. It is `RunStatusProducer`'s `ok`, so the item 7 assertion pins it. Covered by delegation.
9. **The commit-status seam showing the implementer at `Weave` only.** Pinned by `loomcli/wiring_commitstatus_test.go`. It has a row `{NameWeave, "running"}` expecting `"running · Weave · Weaver"`. `Implementer` is set for every row while the other rows still expect the two-field form, so a status that showed the implementer at every row would fail. Covered.
10. **`loomCommitStatusDeps.Implementer` (the `ActiveOrSetting` read, a warn on fallback, then `Title()`).** No test. It is display only and guards nothing critical, so it is no finding.
11. **`weaverengine.Implementer.Title`.** No test. It is display only, so no finding.
12. **`overviewChildStage` drawing the implementer, with the entry number read from the bare producer.** Pinned by `battencli/overview_test.go:109-117`, "6.17 Weave · Weaver". A number looked up with the suffixed row would fall back to the bare row and fail that row. Covered.
13. **`poll` filling `ChildImplementer` only when the child stands at `Weave`, and `resolveChildImplementer`'s fallbacks.** No test. Nothing replaces the `childImplementer` seam (grep of `*_test.go` for `childImplementer` finds no hit). It is display only, so no finding.
14. **`fixerTimeout` moving its seam read into `pairImplementer`.** This is behaviour-preserving. The existing `fixerTimeout` tests in `battencli` cover it. Covered.
15. **Timing: a history row named `Weave`, or the legacy `Webster`, counts under the implementer phase.** Pinned by `reportengine/timing_test.go`: the `loomRowPhases` row for `NameWeave`, and the new table row "a history row named Webster, from before the row was named Weave…" (`timing_test.go:533-545`). That new row is a row in the existing broad `TestComputeTiming`, not a test of its own. Covered.
16. **Renamed test rows across `loomcli`, `loomrecipe`, `loomshed`, `battencli` and `driftengine`.** Each rename keeps its assertions one for one. I found no removed or widened assertion, so nothing is loosened.

**Findings**

- **NIT · consistency · `internal/loomcli/status_test.go:417`.** The subtest is still named `HandbackForWebster` while its row now drives `loomshed.NameWeave`, so the name describes the old row. Evidence: diff piece 011, lines 417-418.

Outside my lens (for the handler): the `childImplementer` field comment at `internal/battencli/overview.go:425` says "a test replaces it", but no test does.

No throwaway repositories were created.

Tool calls:
1. Grep of `*_test.go` for `childImplementer`, `ChildImplementer`, `.Title()` and `pairImplementer`. My context did not show whether any test drives the overview's implementer seam or `Title`.
