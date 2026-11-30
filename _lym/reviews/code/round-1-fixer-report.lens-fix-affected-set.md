```yaml
lens: fix-affected-set
outcome: reported
```

Task: reran the searches for the set-shaped findings (F1, F2, F3, F5, F6, F8, F9, F10, F11) and checked each fix covers every member.

**Findings left unchecked:** none. F3, F5 and F2's sites were checked from context without a new search. F4 and F7 are not set-shaped.

1. **MEDIUM**: F1's deletion of `TestAdd_AdoptLocal/refuses a records branch another records worktree holds`.
   - The records-branch refusal text of `*ErrAdoptLocalCheckedOut` (the holding worktree's name and `git switch --detach`) now has no holder that I found, so this was not a duplicate.
   - The remaining `TestAdd_AdoptOnly` records-held subtest asserts only the type, `Records` and `Branch`.
   - `TestAddPreflightRules/AdoptCheckedOut` asserts only the `FindAdoptCheckedOut` struct, not the text.
   - The removed case also ran the non-adopt-only path (`CodeBranchExists`), while the remaining one runs adopt-only.
   - The commit trailer itself says the text is "no longer asserted on a hub", and I found no assertion of it elsewhere.
   - A fix would be a way-forward substring assertion on the existing records-held subtest.

2. **LOW**: the doc comment of `TestCheckout_RefusesAnotherAnchor` in `internal/fabricengine/checkout_anchor_integration_test.go`.
   - It still says it "covers each way Checkout refuses an anchor".
   - The fix deleted two of those ways (empty own marker, move record); only the file header was updated.

3. **LOW**: F1's deletion of `TestResetHub_AbsentPathIsANoop`.
   - It held that `resetHub` on an absent path succeeds, and the commit trailer admits that a first `--reset` clone "is not otherwise asserted".
   - That is a rule of its own, not a duplicate, so the finding's "duplicates / same rule twice" basis does not cover it.

**Sets that are covered:**
- F6: the only "plan" left in the searched core and engine files is the `doc.go` sentence forbidding the word.
- F8, F9 and F10: no hits for `workspace-content`, `InstallWorkspaceContent`, `isEarlierLayoutLockFile` or the old `HubWorkWayForward(` call shape beyond what the passing build accepts.
- F11: the sentence now names add.
- F1: net test lines over the range are negative on all three counts the parent measured.
- F1: the only references to deleted test names are in `docs/benchmarks` and `docs/research`, which are point-in-time measurement reports.

Tool calls (6):
- `git grep` for old F8/F9/F10 names: failed on pathspec syntax. My context lacked a repo-wide search.
- `git grep -w plan` over core and engine files (F6): my context held only some of those files.
- `git grep` for run-records seam refusals (F11): my context held only the `doc.go` span.
- `git grep` for deleted test names: failed on pathspec syntax. My context lacked a repo-wide search.
- `git show HEAD -U0` filtered to test and subtest lines: needed the committed deletion set to compare with the trailers.
- `git grep` for old names and deleted test references under `internal cmd pattern docs`: my context lacked a repo-wide search.
