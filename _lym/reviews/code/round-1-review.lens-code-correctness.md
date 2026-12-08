```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes on a concrete input. No branch gives a wrong result. I found one swallowed error and one inconsistency in how an unreadable tag is handled.

**Per function or branch: the case I ran, and whether it is correct**

- **`RecordsArchiveTags`, no slugs and no origin:** `TagRefs("archive/")` returns the local tags already sorted, `wanted` keeps all of them, `RemoteURL` fails, and the local tags come back. Correct.
- **`RecordsArchiveTags`, slugs given and a local tag `archive/foo` with no final segment:** `ArchiveTagSlug` returns false, so the tag is dropped. With no slugs it is kept, and reportengine records a Finding for it. Correct.
- **`RecordsArchiveTags`, `RemoteURL` fails for a reason other than a missing origin (unreadable config):** the error is swallowed and only the local tags are returned. Incorrect, see F1.
- **`RecordsArchiveTags`, ls-remote fails (origin unreachable):** the error is wrapped and returned. Correct, and the doc says so.
- **`RecordsArchiveTags`, the name form in a one-repository hub:** `remoteTagsUnder` maps each advertised ref through `ns.LocalRef`, keeps only `refs/tags/archive/…`, and strips `refs/tags/`. The result is the same short form that `TagRefs` and `ArchiveTagSlug` use, so the `held[name]` comparison matches. Correct.
- **`RecordsArchiveTags`, an annotated tag on origin:** the peeled `^{}` line wins, so the commit is the one the tag names. This matches `TagRefs`, which also peels. Correct.
- **`RecordsArchiveTags`, two origin-only tags at the same commit:** the commit list is sorted and compacted, so one SHA is fetched and both tags are listed. Correct.
- **`RecordsArchiveTags`, an origin-only commit already held locally:** it is still passed to the fetch, which succeeds as a no-op. The result is correct, but the step is unneeded, see F3.
- **`RecordsArchiveTags`, the fetch fails:** the error is wrapped with the count of origin-only tags. Correct.
- **`RecordsArchiveTags`, `Log` after the fetch on a cached handle:** `readGoGit` re-syncs packs on every call (`internal/gitrepo/gogit.go:344`) and again on `ErrObjectNotFound`. So a fetch that keeps a new pack is still visible to `Log`. Correct.
- **`RecordsArchiveTags`, an origin tag whose peeled target is not a commit:** the fetch succeeds, then `Log` fails inside `commitByHash`, and the whole listing fails. The local listing silently skips the same kind of tag. Inconsistent, see F2.
- **`RecordsArchiveTags`, the final sort:** by `Committed.Compare`, then by name. This is the same order `TagRefs` uses. Correct.
- **`readSlugFixers`:** its only caller runs it only when `len(slugs) &gt; 0` (`internal/gatecli/report.go:106`), so the variadic's "no slugs means all" case is never reached. `ComputeSlugFixers` filters by slug as well. Correct.
- **`reportengine.Open`:** the tags are now listed first, an error returns `Sources{}` with the same wrap as before, and the records handle is built after the fetch. Correct.
- **`tagDatedCommit` with a new treeish:** `commit-tree` takes the treeish as given, and the `recordsTip^{tree}` argument resolves in the bare repository because the records tip was pushed there. Correct, since the test passes on it.

**Findings**

- **F1. LOW, design.** File: `internal/fabricengine/snapshotrecords.go`, `RecordsArchiveTags`, the `RemoteURL` branch (diff line `if _, urlErr := repo.RemoteURL(originRemoteName); urlErr != nil { return local, nil }`).
  - Any `RemoteURL` error is treated as "no origin". An unreadable config or a go-git open failure then silently drops every origin-only run from the report.
  - That contradicts the function's doc ("A repository with no origin lists its own tags alone") and the summary ("a report never silently drops runs").
  - Evidence: `RemoteURL` returns a distinct `ErrRemoteNotConfigured` for a missing origin (`internal/gitrepo/remote.go:91-99`). Fix: return the local tags only on `errors.Is(urlErr, gitrepo.ErrRemoteNotConfigured)`, and return any other error. `SlugRecordsTags` has the same pattern at `snapshotrecords.go:163`.
- **F2. LOW, design.** File: `internal/fabricengine/snapshotrecords.go`, `RecordsArchiveTags`, the origin-only `Log` loop.
  - An origin archive tag whose target is not a commit fails every report: the fetch succeeds, then `Log` returns an error.
  - The local listing skips such a tag silently (`internal/gitrepo/historyreads.go:35-60`, "a tag that names no commit is skipped").
  - The same bad tag therefore reads differently depending on whether it is held locally or only on origin.
- **F3. LOW, design.** File: `internal/fabricengine/snapshotrecords.go`, `RecordsArchiveTags`, the fetch step.
  - Every origin-only commit is fetched, including ones the store already holds. `SlugRecordsTags` filters these out through `fetchSHAIfMissing`/`SHAExists` (`snapshotrecords.go:117-123`).
  - Once housekeeping has expired tags whose commits are still held, every report runs a network fetch and holds the remote-refs lock even when nothing is missing.
  - This does not change any result.

**Tool calls**

1. Read `readGoGit` and `Repo.Log` in `internal/gitrepo`, to check whether a handle cached before the fetch sees the fetched objects. My context lacked the handle's caching behaviour.

I created no throwaway repository.
