```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

- F1 (stale "at most one stall of its stop or driver" wording): a search for `at most one (stall|of its stop)` and for `one stall (of|per) (its|the) stop` across `.go` and `.md` found no other occurrence.
- F2 (renamed row `AnEndedArbiterStallCoversNoLaterSlowStall`): the old name appears nowhere else, so no reference is left dangling.
- F3 (role text saying a stall "opens there meanwhile"): the phrase appears nowhere else in `contracts`, `internal` or `docs`. The one near-match, `internal/orchengine/watcher.go:1287`, concerns something else.
- F4 (older binary "keeps and ignores" the new fields): the phrase appears nowhere else in the repository's `.md` files. I excluded `.lym/` and the review file from the search. I did not search `_lym` records other than the review, such as other landing or decision files.

Unchecked: nothing in the list, apart from the `_lym` records named under F4.

Tool calls:
1. Combined grep for the F1, F2, F3 and F4 phrases over `.go` and `.md` files, excluding `.lym/` and the review file. I needed it because my context held only the files the fixer read, not the repository.
2. Wider grep for alternate wordings of the F1 and F3 premises under `contracts`, `internal` and `docs`. I needed it because a rephrased copy of those sentences would have escaped the first search.

Throwaway repositories created: none.
