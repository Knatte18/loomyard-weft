```yaml
lens: fix-affected-set
outcome: reported
```

Task: check through the fix-affected-set lens that the fix covers every member of each finding's set.

Unchecked findings: none.

no findings

I reran the searches for the in-place edit sites (`ruby` beside `perl`, F2) and for the places that list or describe the guard's refusals (F5, F6, and the comments for F3 and F4). Each listing site carries the change, and no test or testdata file outside the regenerated settings golden pins the old refusal strings. No throwaway repositories created.

Tool calls:
- `git grep` for the in-place sed and perl spellings: my context showed only some of the files that name them.
- `git grep` for the shell-edit and guard-refusal descriptions: my context held no repository-wide list of them.
- `git grep` for the old refusal strings in tests and testdata: the earlier searches excluded test files.
