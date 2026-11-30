```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of this round's change set against its surroundings.

**LOW**, `internal/shedrecipe/entries_dependencyawait.go` `AlignTip` closure (F7)
- **Summary:** the closure now writes a merge record where no merge ran, and the docs in `landingshed` still say only a merge writes one.
- **Evidence:** the `SetAlignedTip` doc in `internal/landingshed/parentmerge.go` says "An absent record is an error, since only a merge writes one." The `MergeRecord` doc in `internal/landingshed/mergerecord.go` says the record "is one merge of the parent into the task". The rewritten record holds only `ParentBranch`, `MergedTip` and `AlignedTip`, with `TaskBase`, `TaskHead` and `MergeCommit` empty and `UpToDate` false.

I found no other disagreement in what I checked:
- the `jacquard-recipe.yaml` comments for `Ahead-Await` and `Dependency-Await`, which now match F4's clear with no record
- the `docs/overview.md` plan-ahead paragraph
- the docs of the other branch-point readers (`pairMergeBase`, `taskMergeBase`, `gitFacts`)
- the respawn-cap comments

Tool calls:
1. Grepped and read `docs/overview.md` and `contracts/recipes/jacquard-recipe.yaml` for the `Dependency-Await` and respawn text; neither file was in context.
2. Grepped for the other merge-record readers and the plan-ahead mark mentions in `doc.go` files; the full set of readers was not in context.
3. Read the recipe row comments, `taskMergeBase`, `pairMergeBase` and the Finalize merge-record reads; their text was not in context.
