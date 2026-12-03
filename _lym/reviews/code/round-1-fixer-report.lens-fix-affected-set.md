```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the fix for F1 and F2 covers every member of each finding's set (fix-affected-set lens).

Findings left unchecked: none.

no findings

- **F1:** The only place that computes an age from the listing stamp is the Debug line in `internal/battencli/dobbyreads.go`, and it now has the zero-stamp guard. The only non-test `ReadListing` caller is `DobbyViewReader.runs` in the same file. The text that mentions the write time or age either was updated by the fix (the `Read` doc comment, the `status.go` help, `beamcli/doc.go`, the change description) or already agrees with it (`dobbyengine/view.go:20-21` covers the unstamped record). `dobbyengine/doc.go:60-61` describes only the writer.
- **F2:** The tag search over the diff's `internal/dobbyengine` and `internal/battencli` changes shows `written_at` as the stored listing record's new key. `runs_from` and `runs_listed_at` are view output fields. `**Door:** one-way` covers the record change.

Tool calls:
1. Searched `.go` and `.md` files for `RunsListedAt`, `runs_listed_at`, age computations and `ReadListing(`, because my context lacked a repo-wide list of these consumers.
2. Ran `git diff main...HEAD` (stat, plus added serialization tags in `dobbyengine` and `battencli`), because my context lacked the diff's file set and format changes.
3. Searched `dobbyengine/view.go` and `dobbyengine/doc.go` for the listing timestamp and listing record text, because my context held only fragments of those comments.

I created no throwaway repository.
