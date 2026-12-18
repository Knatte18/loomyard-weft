```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix change set against its siblings.

Sets left unchecked: none.

1. **LOW** — `internal/battencli/notices.go`, new `battenWatchedInStep`.
   - The file header still says the file "resolves where batten's notices about one run go". The file now also holds the read-side check of the batten-watched marker, whose writers (`markBattenWatched`, `syncWatchedMarker`) are in `wire.go`.
   - A reader going by the header would not look there for that check.
   - Evidence: the header at `notices.go:1-2` against the function added above `runNoticeSite`. It was moved there from `wire.go` to satisfy the file-length ratchet.

Nothing else disagrees:
- The skip condition matches in the `RunView.ChildDriving` comment, `dobbyengine/doc.go`, the `childDriving` and `dobbyRunViews` comments, the test header and `summary.md`.
- The expected marker content (`BattenDir(prime, slug)`, `NameRunShed`) matches what `wire.go`'s `markWatched` writes.
- The `holdsOrchStrand` rename left no reference behind.
- The new wait reason text appears at one site only.

Tool calls:
- One `grep` for the renamed symbol, the parent-record function and the marker and child-driving wording across `.go` and `.md` files. My context lacked a search that included `docs/`.
