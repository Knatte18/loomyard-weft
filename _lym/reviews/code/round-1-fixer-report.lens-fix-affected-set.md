Findings F1, F2 and F3 are checked below. There are no findings against the fix.

- **F3:** `PushWeft` now appears only in `export_test.go` (its definition) and in three fixture calls that don't depend on a live merge record. Those calls are `onerepository_lifecycle_integration_test.go:126` and `:490`, and `ownerarchive_integration_test.go:171`. No other file or doc still cites `PushWeftUnaffected` or lists `PushWeft` among the verbs a live merge record leaves unaffected. The two doc lines the review named are the only ones in that file.
- **F1:** The base commit's `Add` doc lines that name error types or refusals are all restored. They are `ErrBranchExists`, `*ErrAdoptLocalCheckedOut`, `*ErrRecordsWorktreeNotPair`, `*ErrNotLive` and `ErrPairNotLive`, plus the `opts.Parent` fork contract.
- **Cuts kept as the review told the fixer:** The review said to keep every other cut, so these stay out of the findings:
  - `It checks no source dirt, reads no HEAD, resolves no parent and checks no fork point.`
  - The root-pair lines.
  - The anchor lines, including the refusal `A fork point whose own marker is present but empty is refused before any mutation.`
- **F2:** I did not re-run the size counts. The fixer's adjusted figures match `git diff --numstat` (+13 production lines in `add.go`, net −6 test lines). The size table only reaches the final end state, so it is not independently verified.
- **Left unchecked:** None.

Calls made:
1. `grep -rn PushWeft` over the repo, excluding `_lym`, `.lym` and `.scratch`: to find every remaining mention of `PushWeft` or the removed subtest.
2. `git diff 31dc1eae HEAD -- internal/fabricengine/add.go | grep '^-//'`: to see which base doc lines are still cut, because my context only showed the base file.
