```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix's change set through the fix-consistency lens, meaning siblings and twins of the changed text.

Findings:

1. **LOW** — `internal/battencli/cli.go:109`, the file header, is stale.
   - It says `DobbyViewReader` "draws a live dobby's runs from the dobby's listing record" and "reads the runs of a dobby that is not live from their files".
   - The fix changed `DobbyViewReader.runs` (`internal/battencli/dobbyreads.go:869-872`) to draw from the record only while its PID and StartTicks equal the state record's, and to fall back to the files when the record is absent, undecodable or stamped by another process. The header still describes the old rule: any record on a live dobby.
   - The header is the twin of the `runs` doc comment, which the fix did update. This one was left as it was.

2. **LOW** — `internal/dobbyengine/doc.go:59-60`, the new listing-record bullet, never mentions the stamp.
   - It still says only that "a reader outside the process draws a live dobby's runs from that record". The `Listing` and `runs` docs now say the draw holds only while the writer is the live dobby.
   - F4 asked only for the line move, which was done correctly. This is a reach of F1 into the package doc. It is a smaller gap than the `cli.go` one.

Checked and consistent:
- The F4 line move reads correctly, and the listing bullet now stands whole.
- The F9 PATTERN edit matches `ListingFileName = "listing.json"` under `beam/`.
- The only `ReadListing` callers are `dobbyreads.go` and `passes_test.go`, and both use the new `Listing` return.
- The `recordListing` and `Listing` doc comments agree with the code.
- `DobbyRunsOf`'s doc comment now carries the code-tip re-judge, as the F3 code does.

Calls made:
1. `grep` for `listing record`, `listing.json` and `ListingPath` across `.go` and `.md` files, to find sibling descriptions of the record. My context did not hold the other files that mention it.
2. `Read` of `internal/battencli/cli.go:104-115`, to see the exact header text around line 109. My context did not hold that file.
