```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the review's proposals that the fixer carried out.

**MEDIUM: `readGoGit` after a failed index build (F9 as proposed, on top of F1), `internal/gitrepo/gogit.go`**

Running `read` after `syncPacks` fails, and returning whatever succeeds, can return a silently incomplete result for closures that swallow object errors.

- `TagRefs` (`internal/gitrepo/historyreads.go`) ignores a `repo.TagObject` error, and does `return nil` (skips the tag) when `tag.Commit()` or `repo.CommitObject` fails.
- `blobread.go:419` has the same `if tag, err := repo.TagObject(hash); err == nil` shape. I did not read the rest of that closure.
- Concrete case: the index was dropped by `Reindex`, and one `.idx` fails to load (corrupt, `EACCES`, `EMFILE`, or removed by a concurrent gc between listing and open).
- go-git's `requireIndex` (`storage/filesystem/object.go:53-70`) assigns the map before loading. The first lookup inside `read` gets the load error, which `TagRefs` swallows. Every later lookup trusts the partial map and gets not-found.
- `TagRefs` then returns a short or empty list with a nil error. `readGoGit` returns it, because only `readErr != nil` surfaces `syncErr`.
- This contradicts the new doc sentence "so that a missing index never reads as a missing object", and the PATTERN line "a read that fails reports the build's error" gives no protection here.
- Before this fix, the first `syncPacks` error returned an error.
- A sound alternative is to let `read` run over a failed sync only when it touches no object. For example, the store could expose the build error from the object lookups, or the ref-only readers could skip the sync.

I found no case against the other proposals carried out (F1, F3 to F8, F10).

Calls made:
- grep and sed over `historyreads.go` and the other reader files: the context had no closure bodies showing which ones swallow object errors.
- grep of go-git's `object.go` (`EncodedObject`, `getFromPackfile`): the context showed only `requireIndex` and `HasEncodedObject`.

I created no throwaway repositories.
