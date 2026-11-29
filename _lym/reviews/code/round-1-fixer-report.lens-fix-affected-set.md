```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check, rerunning the searches behind the round's set-shaped findings (F1: paths that write or drop a digest's renames; F2: places that describe the `renames` field).

Findings left unchecked: none. F3 and F4 each concern a single test, not a set.

F1: no findings. The only two `failBatch` calls reached after a successful `PostBatchChecks` are the amendment branches (`recoverbatch.go:831`, `recordbatch.go:610`), and both now pass `Renames`. The other `failBatch` routes (suspect paths, card-not-done, secret paths, correctness and verify findings) run before the pass rewrites any reported rename.

F2 and its twins:

1. **LOW**, the F2 change (`webster-template-master.md:132`); its Go twin was left as it was. `internal/runplan/digest.go:42` still says `Digest.Renames` "are the glyph renames the batch's report lists; the post-batch pass applies them to the cards not yet begun". A merged `recover-batch` digest also holds earlier attempts' renames (`recoverbatch.go:858`), and the pass in that call does not apply those.

2. **LOW**, the F1 wording in `doc.go:214-216` and `summary.md`; two siblings were not narrowed to match. `internal/runplan/state.go:171` still says of a recovery that "its terminal digest lists them beside its own". The summary bullet says `PersistRecoveryTerminal` "lists those renames on the terminal digest". A failed recovery digest is also terminal, and it lists only that attempt's renames, as the new text says: "A failed digest lists only the renames its own attempt's pass applied".

Outside my scope: `internal/weaverengine/resume.go:513` builds a done digest with no `Renames`. This is a different engine, and I did not check it.

Tool calls:
- grep for digest writers, `fail*` helpers and `PostBatchChecks` callers: my context lacked a repo-wide list of these sites outside the files already read.
- grep for prose describing digest renames: my context lacked `digest.go`'s field comment and any other descriptions of the field.
