```yaml
lens: fix-affected-set
outcome: reported
```

Two sites still send the operator to `lym fabric remove` for a review pair. Both are dobby messages that name the slug of an orphan or kept pair, and a review pair can be either.

- **MEDIUM** — `internal/dobbyengine/orphan.go:133`
  - The dobby notice for an orphan pair says "run `lym fabric remove %s` to remove it now".
  - A review pair whose pull request closed becomes an orphan, so that notice reaches it.
  - `lym fabric remove` pushes the records branch under the author's name, which is the defect F1 fixes.
  - The fixer changed the verb, `review.go`, `doc.go` and `prcli` text, but left this twin.
  - The same message also appears in `internal/dobbyengine/leftover.go:239` ("kept pairs stand … `lym fabric remove <slug>`") and `internal/battencli/overviewdobby.go:102`, for pairs kept for a landing or an open pull request.
  - A review pair kept while its pull request is open is listed there too.
- **LOW** — `internal/battencli/cleanup.go:572` and `internal/battencli/resumereconcile.go:130`
  - These name `lym fabric remove` only for cancelled runs' pairs, not review pairs, so they are out of the set.
  - I did not trace them further.

The removal paths themselves are covered. Both callers of the orphan removal go through `RemoveOrphanPair`, which now routes a recorded pair to `removeReviewPair`. Only `internal/pairteardown/leftover.go:105` and `internal/battencli/leftoverpairs.go:65` read the record, and I found no other removal that reads it.

**F2 (unchecked as a set):** I did not rerun it, since the fixer deferred it and nothing in the diff touched it.

Tool calls (1):
1. One grep across the three sets: `fabric remove` text sites, `pr-<number>` sites, and `prreview` record readers. My context lacked the text sites outside `internal/prreview`, `internal/prcli` and `internal/pairteardown`.

No throwaway repositories were created.
