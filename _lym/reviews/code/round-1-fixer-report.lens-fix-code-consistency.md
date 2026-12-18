```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the F1 and F2 change set for consistency with its surroundings and the sets it had to cover.

**MEDIUM — stale seam contract.** The changed text is the `Parked` closure in `internal/loomcli/raddlewiring.go:271`. Its seam doc, `internal/loomshed/raddlefile.go:93`, says Parked returns "the slugs among slugs that stand under a park on the board". The closure now also requires the task to be a draft, so a released task under a later park is dropped. The doc no longer matches what the closure does. The sibling `ReleaseParts` doc at line 91 says "draft tasks … under no park". The fix is to reword line 93, for example "the draft tasks among slugs that stand under a park on the board". The same file's behaviour comments may also need a check against this wording; I did not read them.

**No finding on F1.** I searched for `RaddleFile.ReleaseParts` and `RaddleFile.Parked` across all Go files. The only seam list is `internal/shedrecipe/entries_raddle.go:125-126`, which already has `Parked`. The only exemption table is `internal/battencli/wire_seams_test.go`, which now has `Parked` at line 229. No other CLI exemption table lists `RaddleFile.*` seams.

**Set left unchecked:** the doc and comment mentions of the Parked semantics. I read only `loomshed/raddlefile.go:88-96`. I did not check the `finish` notice wording near `raddlefile.go:587`, or `loomshed/doc.go`.

Throwaway repositories created: none.

Tool calls:
1. Grep for the `RaddleFile.ReleaseParts|RaddleFile.Parked` seam names across the repo, to rerun F1's set search. My context lacked a repo-wide search.
2. Grep for `Parked` in `internal/loomshed`, to find the seam doc and its consumer.
3. Read `internal/loomshed/raddlefile.go` lines 88-96, to see the seam doc text.
