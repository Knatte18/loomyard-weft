```yaml
lens: fix-way-forward
outcome: reported
```

fix-way-forward lens: checked each step, row and test the fix introduced against the state it names.

No findings.

- **Orphan-session steps (D6 Recovery bullet).** `TestSmokeOrphanSession` already runs these subtests in this order on one orphaned fixture: `DiagnosticVerbsNameTheOrphanSessionRatherThanPointingAtResume`, `RemoveNeverKillsASiblingWorktreesPane`, `DownReportsTheSessionItAbandons`, then `TheNamedRemedyClearsTheRefusal`. Folding them as steps of one subtest keeps that state, so each step can be reached and the remedy step leaves the fixture unrefused. D4's general rule already gives this subtest its own hub and key, because it runs down.
- **Reclaim fold (D2 and D5 family 1).** `TestAddStrand_ReclaimsADeadHoldersName` exists at tier2 (`strand_integration_test.go:248`), and family 1 is a tier2 rig flow, so the fold can be carried out.
- **Generation pin (D2).** `TestAdoptPaneGenerationLocked_RefusesAnUnprobeableRecordedSession` exists and is built from `answerGenerations` answers it already scripts, so it can be taken over with no new answers.
- **Strand-window target pin (D2).** Its `list-panes -s` and `list-windows` calls (`windowtarget.go:45,56`) can be reached through the fake's derived `@0` listing and its default empty answer (`faketmux_test.go:24,45-61`).
- **Sibling-down subtest and serial tier0 test.** The CLI lifecycle subtest for a down beside a sibling takes its own hub under D4. The serial tier0 test needs no new state.

Throwaway repositories created: none.

Tool calls:
- Grepped the `t.Run` lines and comments of `TestSmokeOrphanSession` in `internal/reedcli/smoke_staterecovery_test.go`. My context held only the line numbers of two of its subtests, not their order or the remedy step.
