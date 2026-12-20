```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the goal points of the board entry.

**Decisions.** The record is a decision record alone with no `Added after Discussion` entries, so the decisions are the goal points under `## Goal`:
- **G1** — Find the tests in `internal/configcli` that build a hub, pair, repository or worktree per test or subtest, and fold them into a few ordered flows that build each once.
- **G2** — Reuse one fixture across steps where a step resets only the state it asserts on. A failed step ends its flow.
- **G3** — Keep every rule the deleted tests checked, as a row of a kept table or a step of a kept flow.
- **G4** — Change no production code beyond what a shared fixture needs.
- **G5** — If a fold sheds little, say so in the change description and land only what clearly cuts cost.
- **G6 (Measure)** — State processes, git calls and top-level tests before and after, as the record says.

**Changes.**
- **C1** — Delete `boardrefresh_integration_test.go` and add the step "a config write from the prime re-renders the board only for a key the board shows" (`configcli_integration_test.go:836-893`).
  - Traces to G1, G2 and G3.
  - All 10 rows are kept with the same args, `wantRender` and `wantPage`.
  - The README path is still the one the deleted test checked: `boardDir` at `configcli_integration_test.go:68` is `fabriclayout.BoardDir(h.Location.HubPath)`.
- **C2** — The `profiles.yaml` restore in the retired-keys reconcile step (`configcli_integration_test.go:701-710`).
  - Forced by C1: without it, the new step's `profiles` write would hit the leftover retired profile.
  - This is the per-step reset that G2 describes.
- **C3** — The doc-comment lines on `TestConfigOverRealHub` (`configcli_integration_test.go:48`, `:50-51`) and the `hubgeom` import (`:36`).
  - Forced by C1.

**Per decision.**
- **G1** — Built by C1. The only remaining extra fixture is `TestConfigReconcileInGitRepo`, which runs one `git init` for its whole flow (`reconcile_integration_test.go:54-61`). It already builds its repository once, so it is no per-test build.
- **G2** — Built by C1 and C2, except the "a failed step ends its flow" half (see F1).
- **G3** — Built by C1.
- **G4** — Met: the diff touches no production file.
- **G5** — Built in the change description: `summary.md:15-17` says the fold sheds little and why.
- **G6** — Built in the change description: `summary.md:21-28` gives 202→201 processes, 202→201 git calls and 16→15 top-level tests. The tier2 baseline and the latest figures match `lym gate report` package_costs, which is already in context.

**Findings.**

1. **F1 — LOW, scope.** Location: `internal/configcli/configcli_integration_test.go:838`.
   - Summary: the new step's `t.Run` result is not checked, so a failed re-render step does not end the flow. The Seed-Child step at `:896` still runs after a failure.
   - This leaves G2's "a failed step ends its flow" unbuilt for the folded step. The deleted test was its own flow, so a failure there ended it.
   - The surrounding steps also leave `t.Run` unchecked; only the first step at `:74`/`:148-150` ends the flow on failure.
   - Fix: wrap the step in `if !t.Run(...) { return }`, or rule that the flow's existing pattern stands.
   - Evidence: `configcli_integration_test.go:74`, `:148-150`, `:838`, `:896`; `decision-record.md:13`.

No unrequested-scope findings: every change traces to G1–G3 or is forced by C1.

Tool calls: none. No throwaway repositories created.
