```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. It traces each change in the diff to a goal point of the board entry, and checks each goal point for a change that builds it.

**Decisions.** The record has a board entry under `## Goal` and no `Added after Discussion` entries.
- **G1.** Fold the tests that build a hub, pair, repository or worktree for each test into a few ordered flows that build each once.
- **G2.** Reuse one fixture across steps where a step resets only the state it asserts on. A failed step ends its flow.
- **G3.** Keep every rule the deleted tests checked, as a row or a step.
- **G4.** Change no production code beyond what a shared fixture needs.
- **G5.** If the fold sheds little, say so and land only what clearly cuts cost.
- **G6 (Measure).** Give processes, git calls and top-level tests before and after.
  - Before is the farm's tier2 baseline.
  - After is one call, `lym gate test --tier tier2 --host farm &lt;package&gt;`, on the branch tip.
  - No base checkout and no call on this machine.

**Changes.**
- **C1.** Five top-level tests become `TestAgentPolicy_ATaskSessionInAHub`, which builds one hub, both pairs and one session (`agentpolicy_hub_linux_test.go:44-58`). The steps are joined by `if !t.Run(...) { return }`. Traces to G1 and G2.
- **C2.** The old read/write scope test and the index-and-refs test become one step, `ReadsTheHubAndWritesItsWorktreeAndIndexAlone`. Their assertions are kept. Traces to G1 and G3.
- **C3.** The other three tests become the steps `CodeItStartsWritesTheWorktreeAndNotTheAccount`, `RunsTheRmWrapperClaudeCodeWrites` and `ABashOnASocketReadsNoStartupFileOfTheUser`. Traces to G1 and G3.
- **C4.** The go language row is set once, before the session starts, for every step. Only the nested-code test set it before. This is forced by C1's shared fixture, so it traces to G2.
- **C5.** The five doc comments move into comments above each step. The flow gets a new doc comment that names the tent mark. Forced by C1.

**Per decision.**
- G1: C1, C2, C3.
- G2: C1, C4.
- G3: C2, C3.
- G4: no production file in the diff (the diffstat shows one test file only), so G4 holds.
- G5: no change needed, since the fold sheds setups.
- G6: not part of the code diff. It is built only in `_lym/landing/summary.md`, which departs from it (findings 1 and 2).

**Findings**

1. **MEDIUM, scope, `_lym/landing/summary.md` (the line beginning "On this machine the flow alone").**
   - The change description reports a run on this machine: "On this machine the flow alone, run in full, started 138 processes and 136 git calls."
   - The Measure section in `_lym/discussion/decision-record.md:21` forbids that: "No base checkout and no call on this machine." This machine's hostname is `Neve`.
   - The fix drops that figure, along with the "passed in full on this machine" proof under "To check by hand", or states it as outside the measure.

2. **MEDIUM, scope, `_lym/landing/summary.md` (the "After" column and the line beginning "After is one full run").**
   - The Measure asks for after figures from one call, `lym gate test --tier tier2 --host farm internal/tenting`, on the branch tip. The summary does not name such a call.
   - The 133 / 131 it reports equal the tier1 `latest` in `lym gate report` package_costs: host septim, measured 09:14:31, from the `darn-write` call.
   - The tier2 `latest` for the same package on septim reads 271 processes and 265 git calls, measured at 09:22:05, after the tip commit at 09:10:38. That is next to the 275 / 268 baseline, so the claimed drop is not shown by the tier2 measure the record names.
   - The fix reruns the named tier2 farm call on the tip and reports its figures, or explains the 271 / 265 reading.

Out of lens, in one sentence: `pattern/PATTERN-tent-git-writes.md:132` still names the deleted test `TestAgentPolicy_ATaskSessionWritesItsIndexAndNoRefOfEitherStore`, a stale document the fold forces and the diff does not update (the code-affected-set lens owns it).

Tool calls: none. Every fact above came from the context I inherited (the diff piece, the decision record, `summary.md`, the `lym gate report` output, `hostname` and `git log`). I created no throwaway repository.
