---
round: 1
focus:
  - "internal/fabricengine/anchoredrecords.go, Log: compare the doc comment on each commit's changed paths with what the empty-PathPrefix branch returns on an anchored hub, then check what every caller of Records.Log does with Paths and Message (landings.go readCheckpoints and walkTagHistory and its visitors, batten.go, timingwaits.go)."
  - "Anchor resolution per revision: Log takes the anchor of the tip, while FileAtRevision takes the anchor of each commit read. Settle whether batten.go, timingwaits.go and the landing walk stay correct across a records history whose anchor marker was added or changed, and whether a revision with no marker or a blank one resolves as fabricengine's treeAnchor readers do."
  - "Completeness of the 'check every other reader of an archive tag's tree' item: enumerate the readers yourself, including those outside internal/reportengine (gatecli fixer tally, pairteardown, battencli, fabricengine, tools/tokencount and any other tool), and settle for each whether it joins the anchor exactly once. Include path values that now feed both a tree read and a disk or output path, such as ExtractLanded's destinations, KeptRecords and Finding.File."
  - "Test coverage against the record: for each of the cost, timing and landed reports, find the test that runs it over a subdirectory-anchored hub and check that it asserts a landed run is actually read. Also check the changed tests in internal/reportcli and tools/tokencount still assert what their names and comments say, and whether moving the shared hub fixture to a subdirectory anchor dropped coverage of a root-anchored hub."
  - "tools/tokencount/main.go: the anchor fallback differs between an explicit -weft and the default. Settle whether passing -weft for a subdirectory-anchored hub, on tags that record no marker, finds the runs, and whether the header comment matches the code."
  - "Claims of completion: check the status and outcome lines in docs/research/csharp-run-trial.md and docs/research/README.md, and the rest of that study's text, against what the diff changes and tests."
---

Seed for round 1. The entries are places to look, drawn from the diff and the decision record; none is a judged finding.
