```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1/F2 change set against its sibling text.

**LOW**
- **Changed text:** the F1 qualification "when the record carries one", added to the `DobbyViewReader.Read` doc comment (`internal/battencli/dobbyreads.go`) and to `internal/beamcli/doc.go`.
- **Summary:** the twin in the `battencli` package doc was left unqualified.
- **Evidence:** `internal/battencli/cli.go`, lines 114-115, reads "The view names where its runs came from and when the dobby wrote a record they were drawn from, and each read logs the same at Debug." For a record with no `written_at`, the view omits `runs_listed_at`, and since the F1 fix the Debug line names no write time either. So the sentence now disagrees with the `Read` doc comment it summarises.

The other siblings I checked agree with the change: the doc comments on `view.go` `RunsListedAt` and `listing.go` `WrittenAt`, the `dobbyengine/doc.go` listing bullet, the `status.go` help, and the summary's Design decisions, Merge danger and Debug bullet.

Tool calls:
1. Grep for the `RunsListedAt` and `runs_listed_at` mentions, plus the branch's `--stat`: my context did not show the `view.go` comment text or the full list of changed files.
2. Branch diff of `dobbyengine/doc.go`, `listing.go` and `battencli/cli.go`: these sibling docs were changed by the branch and my context had not shown them.

I created no throwaway repositories.
