```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the fix to the `Parked` closure in `internal/loomcli/raddlewiring.go` and the new entry in `internal/battencli/wire_seams_test.go`.

No findings.

- **`Parked` closure:** `slugs` come from `proposal.Parts[i].Slug` (`internal/loomshed/raddlefile.go:583-587`), so every slug is a part's task slug.
  - A part is a `KindTask` entry, so it appears in the `ListTasksFull` result with its own status.
  - A part still draft and under a park (its own or its project's) gives `parked=true`, so it is named.
  - A part already released has a non-draft status, so `drafts[slug]` is false and it is dropped. This is the F2 premise.
  - A slug missing from `tasks` reads as false from the map and is dropped, the same as a task that is not parked.
  - If `openHubBoard` or `ListTasksFull` fails, the closure returns the error. The caller halts with "read the parks over the filed tasks" (`internal/loomshed/raddlefile.go:587-590`), as before the fix.
- **Draft-only test:** it differs from the review's `Released`-is-zero condition, but a draft with a `Released` stamp is a task re-drafted by `SetRunStatus(..., StatusDraft)`. That task is held, so naming it is right.
- **Shadowing:** the loop variable `slug` shadows the outer `slug` parameter inside the closure. It was already there, and nothing in the closure reads the outer one.
- **Callers:** the signature is unchanged, so no caller is affected.
- **`RaddleFile.Parked` table entry:** the key matches the field name `Parked` on `RaddleFileDeps`. Batten does not set it, and the other `RaddleFile.*` entries use the same reason string.
- **Tests:** the fix added none, and the review asked for none.

Tool calls:
1. Read the `Parked` call site in `internal/loomshed/raddlefile.go`. My context lacked the slug source and the error handling around `Parked`.

I created no throwaway repositories.
