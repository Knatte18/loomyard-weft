```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the board entry's Goal points, and each Goal point to the changes that build it.

**Per change:**
- C1. `TestSandboxNew_DeploysInsideTenter` is deleted. Its `shuttle.tenting` setup, stub tenter and refusing-tenter step now sit inside `TestSandboxVerbs` (cli_integration_test.go:95-120). Traces to Scope bullet 1 (fold per-test hub/pair builds into a few flows) and Scope bullet 3 (keep every rule).
- C2. The `deploys` counter becomes the `deployed` slice, and the first `new` step asserts `deployed[0].Tenter == wantTenter` (:46-50, :136-138). Traces to Scope bullet 3: the deleted test's confinement checks now live in the kept flow.
- C3. `execute` is split out of `run` (:63-79). Forced by C1: the refusing step needs the raw output, which is not JSON.
- C4. Two helpers are added, `writeSeed` and `writeStubTenter` (:278-292). Forced by C1 and C5: the stub is rewritten twice, and the seed is written in `pairOf` and in the darn step.
- C5. The refusal steps share one worktree `other` (no seed, then darn seed, then root), and the step is wrapped in `if !t.Run(...) { return }` (:252-275). Traces to Scope bullet 1 (fewer pair builds) and Scope bullet 2 (reuse a fixture across steps; a failed step ends the flow).
- C6. The doc comment of `TestSandboxVerbs` is rewritten (:37-41). Forced by C1.
- C7. `t.Parallel()` is removed. Forced by C1, since `t.Setenv` cannot run in a parallel test.

**Per decision (Goal points; the record has no `Added after Discussion` entries):**
- Scope 1, fold the per-test builds: built by C1 and C5.
- Scope 2, reuse a fixture where a step resets only what it asserts, and a failed step ends the flow: built by C5 and the existing `if !t.Run` chain. The refusing-tenter step also returns on failure (:109-117).
- Scope 3, keep every rule: built by C1 and C2. No deleted rule is left without a step.
- Scope 4, change no production code: met. The diffstat touches only `internal/hardencli/cli_integration_test.go`.
- Scope 5, say so if the fold sheds little: does not apply. `summary.md` reports 426→279 processes and 425→278 git calls.
- Measure, state processes, git calls and top-level tests before and after: built by `_lym/landing/summary.md:8-14`, not the diff. The handler owns whether those figures are sourced the way Measure asks.

**Findings:** none. No change lacks a decision, and no decision lacks a change.

No tool calls; no throwaway repositories created.
