```yaml
lens: code-scope
outcome: reported
```

Task: map each change in the diff to the board-entry goal point it builds (code-scope lens).

**Decisions.** The record's `## Goal` holds the board entry. The record has no `Added after Discussion` entries.

- **G1** — Move the package's decisions into code that does no I/O, and test them as table rows at tier0.
- **G2** — Keep a few broad tests over one shared rig, only for what a live rig alone shows.
- **G3** — Keep every behaviour the old tests pinned covered, at the cheapest tier.
- **G4** — Measure before and after with the named command, two runs per tier, and give both in the change description.
- **G5** — Measurement calls: two runs per tier on the base, a correctness pass, then two runs per tier on the final commit.
- **Aim** — Make the package's tests fast: 13 s now, target 2 s.

**Per change:**

- **C1** — `configreg` `SettingsMover`, `objectAt`, `holdsOldKey`, `valueAt`, `childAt`, and `MoveSettings` rewritten as a one-call mover (`internal/configreg/runsettings.go`).
  - Traces to the Aim. This is a production change outside the package the entry names, made because profiling put the tests' time in production code. The entry's How steps do not name it, but it serves the stated Aim, and the summary's Design decisions section justifies it.
  - It traces, and it keeps behaviour as the focus asks. No finding.
- **C2** — The `configreg/doc.go` line on `SettingsMover`. Forced by C1.
- **C3** — `ReconcileHubWideAt` split into the `readHubBaseFile` shell and the `decideHubBaseFile`/`moveSettingsBlocks` decision in the new `hubbase.go`. Traces to G1.
- **C4** — The read order changed in `readHubBaseFile`: every absent board file reads the prime's copy, and every seed-only module reads its template base before the decision's early return. Forced in part by C3, but the template base read changes behaviour and no goal point asks for that (finding 1).
- **C5** — The seed, follow, prune and recipe-drop tests converted to `decideHubBaseFile` rows, plus `lookupModule`, `appliedHubBase` and the `testBoardDir`/`testPrimeDir` constants. Traces to G1 and G3.
- **C6** — The new `TestReconcileHubWideAt_WritesOnlyOnApply`, with its dry-run, apply, lens-load, second-apply and unreadable-base subtests. Traces to G2 and G3.
- **C7** — The `//testtiming:keep` reason on the prune test edited to match its new assertions. Forced by C5.
- **C8** — The outcome lines in the `docs/research/README.md` index entry and in the preamble of `test-time-remeasure-2026-12-06/report.md`. Forced by C1, C3 and C5: the repository's research-preamble rule requires the update when a change acts on a study, and the entry's Aim names that study.
- **C9** — The change description's measurements: tier0, before and after, two runs each, with the named command. Traces to G4 and G5. `internal/configsync` has only tier0 tests (no `tiergate.Require(t, 1|2)` in its test files), so one tier is complete.

**Per decision:**

- **G1:** C3, C5.
- **G2:** C6.
- **G3:** C5, C6.
- **G4:** C9.
- **G5:** C9. The correctness pass is not visible in the diff, and nothing contradicts it.
- **Aim:** C1, C3, C5, C9.

Every decision is built by at least one change.

**Findings:**

1. **MEDIUM · scope** — `internal/configsync/configsync.go`, `readHubBaseFile` (the `if m.SeedOnly` read before the decision).
   - Summary: The shell now reads the template base of every seed-only module, including `models`, which is seed-only and not hub-wide, even when its board file is absent and `SeedDefaults` is unset. An unreadable `models.template-base` beside an absent `models.yaml` now fails the whole hub reconcile, where before the base was never read. No goal point licenses that change; the entry asks for a test-speed rewrite and nothing in it changes when a reconcile fails.
   - Evidence:
     - Diff piece 004, the new `readHubBaseFile`: the `if m.SeedOnly { ... readTemplateBase ... return hubBaseFile{}, err }` block runs before `decideHubBaseFile`.
     - The old loop in the same piece: the `!m.HubWide && fileAbsent && !opts.SeedDefaults` `continue` came before `readTemplateBase`.
     - `internal/configreg/configreg.go:183`: `{Name: "models", ..., SeedOnly: true, ...}`, with no `HubWide`.
     - `_lym/landing/summary.md`, Design decisions section, admits the new failure.
   - Fix: skip the template base read in `readHubBaseFile` when `!m.HubWide && absent && !opts.SeedDefaults`, the case the decision returns early on. That needs `opts.SeedDefaults` passed in. This restores the old behaviour, and the claim can then come out of the summary.

Tool calls:
1. `grep` for `SeedOnly: true` registrations under `internal/`: my context did not show which modules are seed-only and not hub-wide, and finding 1 depends on one existing.

Throwaway repositories created: none.
