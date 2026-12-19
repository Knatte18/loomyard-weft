```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the board entry's goal points.

**Per change**

- **C1.** Delete `newPrimeOnlyHub` and switch its 8 call sites to `newStaleHub` (`ensure_integration_test.go`, diff hunks at old lines 231, 941, 1044, 1173, 1217, 1337, 1354, 1378).
  - Traces to: Scope point 5 ("land only what clearly cuts cost") and the Measure aim ("a clear drop in processes and git calls").
  - It drops the second template build. The gate's cost figures show the drop is deterministic: tier2 baseline 880 → latest 836 processes and git calls (`lym gate report`).
- **C2.** Two added doc lines on `staleHub` (`ensure_integration_test.go:222-223`).
  - Forced by C1: the registration now serves the tests whose rules concern the prime alone.

**Per decision** (goal points under `## Goal`; the record has no `Added after Discussion` entries)

- **G1.** Fold per-test hub, pair, repository or worktree builds into a few ordered flows that build each once.
  - Built by: none. The summary's Design decisions declines it under G5.
- **G2.** Reuse one fixture across steps that reset only the state they assert on; a failed step ends its flow.
  - Built by: none, declined under G5 like G1.
- **G3.** Keep every rule the deleted tests checked.
  - Built by C1, trivially: no test or assertion is deleted. The tests are the same 11 functions and their `t.Run` calls.
- **G4.** Change no production code beyond what a shared fixture needs.
  - Holds: the diff touches only `ensure_integration_test.go`.
- **G5.** If a fold sheds little, say so in the change description and land only what clearly cuts cost.
  - Built by C1 and by `_lym/landing/summary.md` § Design decisions.
- **Measure.** Processes, git calls and top-level tests before and after, from the gate's cost figures, on one host.
  - Built by the summary table: 880/880/30 → 836/836/30 on septim.
  - The "after" figures match `lym gate report`'s tier2 `latest`, measured on septim. The "before" figure matches the tier2 baseline counts.

**Findings**

1. **LOW**, class `consistency`, at `_lym/landing/summary.md` § Design decisions, first bullet.
   - Summary: the reason given for not folding understates what a fold would save.
   - The bullet says a fold "saves about one process per test", since a copy starts one git process. The copy part holds: `foldRelocatedBinding` makes one `git commit --amend` (`internal/hubforge/template.go:532`).
   - But the subtests of one test also repeat their shared setup on each copy, and a fold could share it:
     - In `TestEnsure_LeavesAPrimeBeamFileItMustNotCommitInto` (`ensure_integration_test.go:1172-1174`), each of the 4 subtests runs `commitBoardBeamSettings`. That is 4 git calls each: `gitkit.CommitFile` makes 3 (`internal/gitkit/query.go:172-174`), plus `remote remove` at `ensure_integration_test.go:893`.
     - Each of the 2 subtests of `TestEnsure_UnpushedHubWideCommit` runs `arrangeUnpushedHubWide` (`ensure_integration_test.go:1283-1313`). That is a delete commit, a push and a full `Ensure` walk.
   - The conclusion that a fold sheds little may still hold against 836, but G5's "say so" rests on a figure that leaves this setup out.
   - Fix: restate the saving to count each subtest's repeated setup (about 5 git calls per subtest of the beam table, plus the setup walk of the unpushed pair), or measure one folded flow.

No `scope` finding: every change traces to G5 or Measure, or is forced by C1. G1 and G2 have no change only because G5 lets the writer decline them, and the summary does say so.

Tool calls:
1. Read `internal/gitkit/query.go` `CommitFile` to count the git calls each subtest's setup repeats. The manifest did not cover gitkit.

No throwaway repositories created.
