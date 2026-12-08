```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the Goal points of the decision record.

**Decisions** (the record has only its `## Goal`; it has no `Added after Discussion` entries, no `## Rulings` and no plan):
- **G1:** reports, meaning `reportengine` and gatecli's `readSlugFixers`, read origin's archive tags as well as the local ones, fetching the commits on demand, so runs older than `fabric.archive_tag_retention_days` appear in reports again.
- **G2 (background):** the earlier arbiter ruling accepted the gap and wrote it into `internal/reportengine/doc.go`'s run-unit section and into `PATTERN-pair-remote`'s `lym report landed` sentence. Once G1 closes the gap, both sentences have to change with it.

**Per change:**
- **C1** adds `fabricengine.RecordsArchiveTags` and rewrites the `snapshotrecords.go` file header (`internal/fabricengine/snapshotrecords.go:1-4,201-275`). Traces to G1; this is the on-demand origin read and fetch.
- **C2** makes `reportengine.Open` take its tags from `RecordsArchiveTags` and updates the `Sources.Tags` and `Open` doc comments (`internal/reportengine/source.go`). Traces to G1, the `reportengine` half.
- **C3** makes `readSlugFixers` take its tags from `RecordsArchiveTags(root, slugs...)`, with a matching doc line (`internal/gatecli/report.go:121-132`). Traces to G1, the `readSlugFixers` half.
- **C4** rewrites the run-unit section of `internal/reportengine/doc.go` and its write statement. C2 forces this, and it replaces the gap sentence that G2 names.
- **C5** rewrites the `landed` help text in `internal/reportcli/landed.go:94-97`. C2 forces it, because the text said "reads only the archive tags the local records repository holds".
- **C6** rewrites the "Archive tags are kept" rule in `pattern/PATTERN-pair-remote.md:174-175`. C2 and C3 force it; it is the other sentence G2 names.
- **C7** extends the broad test `TestRemove_ArchivesTheRecordsTipAndTearsThePairDown/WithRemote` and gives `tagDatedCommit` a `treeish` parameter (`internal/fabricengine/broadflows_test.go`, `broadrig_test.go`). C1 forces this as its test; the parameter is what lets the test build a commit only origin holds.

**Per decision:**
- **G1:** built by C1, C2 and C3.
- **G2:** carried by C4 and C6.

**Findings:** none. Every change traces to G1 or is forced by a change that does, and both Goal points have changes that build them. No commit in the range has a `Pattern-Departure:` trailer, and none is needed, because nothing departs from the record. Whether the diff left other help texts stale (the "writes nothing" lines in `reportcli`) is a question for the affected-set lens.

Tool calls: none. I created no throwaway repositories.
