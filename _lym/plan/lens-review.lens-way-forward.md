```yaml
lens: way-forward
outcome: reported
```

Way-forward lens review of the plan's refusal, stop, reset and recovery steps.

**Findings**

1. **MEDIUM**: the cut cards' after-cut proof and restore step (cards 5, 9, 16, 23, 31 and 38, plus the "Deletion by the redundancy report" Shared Decision).
   - **Summary:** the restore step cannot work from the state it is given. The run after the cut is told to find "a deleted test whose blocks no kept test covers" and restore it. That run only measures the tests still present, so it holds no record of a deleted test's blocks and cannot name one.
   - **Evidence:** `cmd/testtiming/redundancy.go:122-139` sorts only the tests listed now into candidates, kept and uncovered, and writes one row per present test. Nothing compares the run with the earlier one.
   - **Way forward:** take the proof from the run before the cut. Delete only tests that run lists as covered (the "Covering tests" column) and removable. The after run then confirms that no kept test has become uncovered.
2. **MEDIUM**: the same cut cards and Shared Decision.
   - **Summary:** the cards say to delete "each test the redundancy report lists" whose rule a kept test holds. The tool says only the removable set may be deleted together. Two candidates that cover each other can both be listed, and deleting both loses their blocks with no warning.
   - **Evidence:** `cmd/testtiming/redundancy.go:39-40` says `removable` is set by the greedy pass, so the test is "deletable together with the other removable tests". Line 185 writes "Only the removable set may be deleted together".
   - **Way forward:** limit the report-driven deletion to rows marked Removable, and judge any other candidate on its own.
3. **MEDIUM**: card 39 (measure-after), its recovery step.
   - **Summary:** the step says that when a package is past a figure, it "goes back to its cut card's method: a flow is trimmed or a further covered test goes". The CPU-time case is handled the same way. Card 39's only target is `_lym/landing/test-cut-figures.md`, and by then the cut cards are done and frozen. No card can carry the trim or deletion, so the step cannot run from the state it names.
   - **Evidence:** card 39 lists only `**Edit:** _lym/landing/test-cut-figures.md`. The rubric's Write surface section says a done card is frozen, and a fix to its work is a follow-up card inserted after the last begun batch.
   - **Way forward:** either have card 39 name a follow-up card through `lym loom insert-card` as the next step, or move the D6 check into each cut card. Each cut card would run its own package's `tier1` call and compare against its before row before it finishes.
4. **LOW**: card 1 (measure-before).
   - **Summary:** the card names no next step for a whole-package `tier1` call that fails on the unchanged tree, for example a flaky test or a cost refusal. A failed call may leave no fresh `package_costs` row. The fallback rule only covers a row older than the call, not a call that stopped part-way.
   - **Evidence:** card 1's Intent covers an "older" row and "no `tier1` row at all", and nothing else.
5. **LOW**: the before and after redundancy runs, all cut cards.
   - **Summary:** every run writes to the same `-out .scratch/test-redundancy-test-cut-shed.md`, and a later run of the same package splices over its section. The before candidate list, which the figures section must quote, is lost unless it is copied out first. No card orders that copy.
   - **Evidence:** the `cmd/testtiming/main.go` doc, which I read during exploration, says "Any other run splices into the existing report. The measured packages' sections change."
   - **Way forward:** add an explicit "copy the before list into the figures file before deleting" step, or give each run its own `-out` file under `.scratch/`.
6. **LOW**, not strictly my lens: card 9.
   - **Summary:** "The two `tier1` tests stay only if their clean-gate and harden-key cases need a real git worktree" leaves a fact to be found out at run time, which is a research step. The exploration already knows the answer: the clean gate lints a real git worktree, and the harden gate lints the overview over a git repository. So both need git.

Tool calls made beyond the inherited context:
- Grepped `cmd/testtiming/redundancy.go` for what the report records (removable, contained, uncovered). My context lacked whether the report can show a deleted test's lost blocks and what the removable set means.
