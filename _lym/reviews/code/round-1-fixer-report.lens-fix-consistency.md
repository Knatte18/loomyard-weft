```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix set for stale twins and sibling disagreements (lens fix-consistency).

Findings:

1. **LOW** — `internal/gateslot/doc.go:106`
   - Changed text: the F6 edit added the source-index sentence to `PrebuiltDir` (`internal/gateslot/pool.go:139-141`).
   - Summary: the package doc is the twin of that doc comment, and it still describes the store as keyed by content alone.
   - Evidence: `doc.go:106` reads "A tagged gate run keeps the `lym` it built there under a name derived from the binary's content". It was not updated, so a reader of the package doc still doesn't learn of the `source-` index entries that `PrebuiltDir`'s doc now names.

2. **LOW** — `internal/gaterun/prebuild.go:4`
   - Changed text: the F1 and F6 wording that the store also holds source index entries.
   - Summary: the file header calls the store "content-addressed" and, in the same sentence, says it also indexes by source. That is consistent with the new `PrebuildLym` doc line ("A build whose source changed while it ran is not indexed").
   - Evidence: no disagreement; this is noted only because it is a twin I checked. No action needed.

3. **LOW** — `_lym/landing/summary.md`, lines 24-26
   - Changed text: F2 deleted the farm-stamp sentence.
   - Summary: the sentences kept around it still read as if the stamp reaches every caller of `PrebuildLym`. "Its `Stamp` field turns the index on. A gate call stamps with HEAD's commit…" does stay true, because `LymBuild.Stamp` remains. The new design bullet explains the farm, so the two agree.
   - Evidence: `LymBuild.Stamp` remains at `prebuild.go:52-54` and `gatecli/starttree.go:53` sets it. No finding.

4. **LOW** — `internal/gaterun/sourcekey.go:50`
   - Changed text: `BuildStamp` remains exported after F2 removed `farmserve`'s use.
   - Summary: its remaining callers are `gatecli/starttree.go:46` and the doc references. Nothing is dead, and the doc comment names `LymBuild`'s Stamp, which still exists, so it is consistent.
   - Evidence: grep shows `BuildStamp` used at `starttree.go:46`. No finding.

Item 3 is only a check that passed. Only finding 1 is a real gap; items 2 to 4 are checks that passed.

Calls made:
- One Bash call: grep for the twins of the changed wording across `internal` and `docs`, plus the top and `BuildStamp` section of `sourcekey.go`. Context lacked every file other than the ones I had read.

No throwaway repositories created.
