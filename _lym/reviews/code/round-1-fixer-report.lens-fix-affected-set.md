```yaml
lens: fix-affected-set
outcome: reported
```

Task: check, through the fix-affected-set lens, that the fixes cover every member of each finding's set (callers, sites, stencils).

Findings checked: F1 to F6. F7 to F13 I left unchecked, because their premises are single sites with no set to search.

No findings.

- **F2:** `handRunLine` has three callers, in `dobbydeps.go` at lines 480, 632 and 635. They pass `runNoticeTags`, `gateHoldTags` and `nil`. The only other seams that post with a topic are the run-notice and gate-hold direct posts, so the review's two topic sources are covered. The chase and run-watch direct posts carry `Run` only, so `nil` is correct for them.
- **F3 and F10:** `autonomyengine.Deps{` is built in two places, `dobbyautonomy.go` and `module_test.go`, and both use the new `Runs` signature. The only production caller of `Deps.Runs` is `settleForwards`. The other `.Runs()` hits belong to other types.
- **F1:** `dispatch` is the only place that builds forward tags, and the notice sent by `mailInformation` also goes through it, so every forward now falls back to `item.Slug`.
- **F5:** no other stencil in `contracts/stencils/autonomy/` refers to a level the quote names. The chase and gate-hold stencils have no such reference.
- **F6:** the remaining `never relay` text is in `autonomy-kind-run-notice.md`, at line 13 (`settle: operator`) and line 16 (`Never relay a halt outside the list`). The review named only the question and run-post stencils. The new precedence sentence in the operator and held frames covers these two lines, so I did not raise a finding. The run-post stencil never contained a `never relay` sentence, so no change was needed there.

Tool calls:
1. Grep for `handRunLine(`, `Deps{` and `.Runs()` across `internal`, to find every caller of the changed signatures.
2. Grep for `never relay`, `level the` and `names` in the autonomy stencils. I ran it in the same command as call 1.
3. Grep for `PostTags{` outside `creelengine`, to find every other post that carries a topic.

No throwaway repositories were created.
