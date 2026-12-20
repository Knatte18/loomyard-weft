```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to a goal point of the board entry or to an `Added after Discussion` entry.

**Decisions**
- G1: fold the tests that build a hub, pair, repository or worktree per test or subtest into a few ordered flows that build each once.
- G2: reuse one fixture across steps where a step resets only the state it asserts on; a failed step ends its flow.
- G3: keep every rule the deleted tests checked, as a row or a step.
- G4: change no production code beyond what a shared fixture needs.
- G5: if the fold sheds little, say so and land only what clearly cuts cost.
- G6 (Measure): state processes, git calls and top-level tests before and after in the change description.
- A1 (Added after Discussion, 2026-12-20): repeat the after measurement once on the fixed tip, and state that the first call failed on a fixture path clash and was repeated.

**Per change**
- C1, `TestHub` flow (`preflight_integration_test.go:469`): folds the old `TestHealthyHub`, all 16 rows of `TestCheckResolved_Failures`, the `.` anchor of `TestCheckResolved_LymOwnStateIsExempt`, `TestCheckResolved_MissingOptionalJunctionIsAJunctionFault`, and the Refuse and HubMissingBoardLym rows of `TestResolveMode`. Traces to G1 and G2.
- C2, the `corruption` type and its restore helpers (`rename`, `writeUntracked`, `modifyReadme`, `divergeCodeBranch`, `breakJunction`, the ConfigLoadFailed restore), plus the `step` and `failureRow` types and the `failureRows` extraction. Forced by C1 under G2, since the old rows deleted state and the shared hub must be put back.
- C3, the change from `os.RemoveAll` to rename-aside for `.git`, the paired records worktree and the board `_lym`. Forced by C1 under G2.
- C4, removal of `setupFixture`. Forced by C1, which leaves it with no caller.
- C5, `assertCheckResolved` and `assertLymOwnStateIsExempt` extracted as helpers. Forced: two call sites each (the flow and the subpath test, and the flow steps).
- C6, `TestCheckResolved_LymOwnStateIsExemptBelowASubpathAnchor` (`:684`), the one separate hub. Traces to G1 and G3, keeping the `backend` anchor rule.
- C7, `TestOutsideAHub` (`:697`): merges `TestCheck_NotAGitRepo` with the three standalone rows of `TestResolveMode`.
  - Those cases build no hub, so the merge cuts no process.
  - It cuts one top-level test, which G6 counts.
  - The rows that remained after C1 moved the hub rows out needed a home anyway.
  - Traces to G1 and G6 as part of the fold's reorganisation. Borderline, no finding.
- C8, comment edits: the file header, the `failureRows` doc dropping the `healthy-typed-reason` cross-reference, the reworded PrimeNameFailure row comment, and the rationale comments moved into steps. Forced by C1 to C3, because the moved and changed code made them stale.
- C9, commit `259cb1bb1`, which renames `nested` to `mode-probe`. This is the fixture-clash fix A1 presupposes, so it traces to A1.
- C10, `_lym/landing/summary.md`: the figures table (320/320/7 before, 208/208/4 after) and the account of the repeated call. Traces to G6 and A1.
  - The before figure matches the tier2 baseline in `lym gate report`.
  - The top-level counts check out: 6 integration tests plus `TestReport_AddFailure` before, 3 plus 1 after.

**Per decision**
- G1: C1, C6, C7.
- G2: C1, C2, C3.
- G3: C1, C6, C7.
  - Every old row and step maps to a new one: 5 healthy steps, 16 failure rows, both own-state anchors, the Reconcile repair and 5 ResolveMode rows.
  - Every rationale comment survives in a step or test doc.
- G4: built. The diff touches only `internal/preflight/preflight_integration_test.go`.
- G5: not applicable. The fold cuts 320 processes and git calls to 208.
- G6: C10.
- A1: C9 and C10. The summary states that the first after call stopped on the fixture path clash and that its figures come from the repeat.

**Findings:** none. Every change traces to a goal point or an `Added after Discussion` entry, or is an edit a traced change forces, and every decision has a change that builds it.

Tool calls: none. Everything came from the inherited context: the diff, the board entry, the decision record, the summary, the base test names, `git log` and the `lym gate report` package costs.

No throwaway repositories were created.
