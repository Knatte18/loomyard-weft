```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun each set-premise finding's search and check the fix covers every member.

**Findings left unchecked:** none.

**no findings**

- **F1:** no other statement in the study, the index or the change description places the denial's cause. The summary's "The cause on Septim was not traced" draws no conclusion.
- **F2:** L3 is the only locally run row without separate Build and Tests figures, and the new note covers it. F1 and F2 are covered by the existing "not known" sentence.
- **F3:** the study holds the only quote of the full call. The added `--tier` and `--host` values cover both tiers and both hosts in the table.
- **F4:** each of the tier-run logs from `20261203T15*` holds the notice once, and the build logs hold none. "Every .NET tier run" holds, and no other copy quotes `tier0` for all runs.
- **F5:** "nothing new" no longer appears in the searched files. The change description now agrees with the study's "F2 sent none and almost no tree".

Outside the fix's scope: the untouched "Every later run found the projects up to date for restore" also reads as covering F1 and F2, which never restored. The untouched "The log holds the one shell line" overlooks the notice line that the F2 log also holds.

Calls made (3 of 6; no throwaway repositories created):
- `grep` for cause and denial wording in the study, index and change description: my context lacked the index.
- `grep` for the other fixed phrases in the same files: my context lacked the index and had no search of the post-edit text.
- `grep -c` for the notice in each run log: this reran F4's set with a count per log.
