```yaml
lens: fix-affected-set
outcome: reported
```

Lens fix-affected-set: rechecked the key-set premises behind F1, F2, F5 and F6.

- **F1** (`ClearProjectRunStatus` / `ClearStatus`): the search finds no remaining reference in `internal`, `contracts` or `docs`. Covered.
- **F5** (`raddleEntryTask`, `entryNotTask`, "no longer a task"): the search finds no remaining reference in `internal`. Covered.
- **F6** ("filing-mark" / "filing mark"): the search finds no remaining mention in `internal` or `contracts`. Covered.
- **F2** (the removed `split.*` keys): `internal/loomengine/config.go:696-703` holds all eight dotted keys the review named. The remaining `split` hits are unrelated: `raddleparser/proposal.go:153`, `loomengine/jacquard.go:82` and `loomengine/keys.go:121`. Covered for the dotted keys.

One finding, outside what the review proposed:

- **LOW**, `internal/loomengine/config.go` (`RetiredKeys`): the flat `split_*` names, such as `split_reviewer_model`, are not retired. A search for `split_(reviewer|fixer|judge|max|hard|auto)` in Go files finds no hit. The edited `_lym/landing/summary.md` bullet says a flat `split_*` key is warned as unknown in the default and worktree layers, which holds. Whether a local-layer flat `split_*` key was refused through the removed move-table rows or admitted, I could not establish, since I did not read the move table at the base. If it was refused as a moved name, it is now refused as "not in the loom template". The edited summary bullet says a local-layer key is admitted or refused by its former category, which does not cover flat names.

Unchecked: F3, F4, F7 and F8 have no set premise.

Throwaway repositories created: none.

Tool calls:
1. Bash greps for the F1, F5 and F6 sets: confirm no leftover references; my context held the diff but not the repo-wide search results.
2. Bash greps for the F2 dotted and flat split keys: confirm retirement coverage; my context lacked a repo-wide search for them.
