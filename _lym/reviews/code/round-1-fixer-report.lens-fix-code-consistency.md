```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix change set.

Unchecked sets: none.

No findings.
- F2: every `InstallReplay` site I checked comes after its hub copy.
- F3: no "no after figure" or "has run yet" wording remains in the study, its index entry or the change description.
- F5: `landpull` was the per-row copy loop the finding named; the per-row copy left in `catchupflow` has its stated corruption reason.
- F6 and F7: the dead-port `set-url` sites in `catchupflow` and `readoptflow` each have a cleanup restore.
- F9: the listing record the same step writes is also removed by the step.
- F11: the search over removed test names turned up only names that still exist.

Tool calls, each for something my context lacked:
1. grep `InstallReplay` with context: the install order in the files not fully read.
2. git diff and `git grep` for removed test names: references outside `wire_test.go`.
3. grep for remote and ref mutations in the flow files: sibling sites without a restore.
4. grep for hub copy sites: the per-row copy set.
5. grep for stale figure wording in `docs`, `pattern` and the change description: its output was too large to use, and call 6 reran it narrowed.
6. grep dobby cleanups and listing path, plus the narrowed figure search: the rest of the view-reader step was not in context.

I created no throwaway repository. I wrote one temporary list of test names to `/tmp/claude-1000/s/178813765820/scratchpad/deleted`.
