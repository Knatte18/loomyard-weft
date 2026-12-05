---
round: 1
focus:
  - "internal/reportengine/landed.go `earliestLanding` and the `Since` fold in `ListLanded`: settle whether the floor can ever sit after a commit the time join or the exact join would map to a derived run of the slug, so a landing the unbounded join found is now lost or mis-joined."
  - "internal/reportengine/landed.go `ListLanded`: settle whether the `Since` floor is a correct bound for the board and parent-branch walks in `Compute`, including a floor of zero, a task commit older than the pair's opening, and a task commit the parent repository does not hold."
  - "internal/reportengine/runs.go `selectRuns` and `readSources`: settle whether the refactor keeps non-join callers' behavior identical (findings order, `Sources`, `LLMSteps` initialisation moved into the row literal, error returns) and whether anything downstream of a `joinOnly` run dereferences the now-nil batten index or the now-unread records."
  - "internal/reportengine/landings.go `walkTagHistory` and `taskCommitBelow`: settle whether the paging, with `visited` skipping already-seen commits and a short page ending the walk, visits each commit once and ends exactly as the old loop did, including a history of exactly one page size."
  - "internal/reportengine/landings.go `readLandings` with `joinOnly`: settle whether skipping `readOlderLabels` changes the joined landing commit or only the labels, and whether the `report.go` option comment states what the code does."
  - "The decision record asks for a test over an archive tag that proves the extract finishes in seconds on a landed slug: settle whether `TestListLanded` cases and the fake-repo assertions would fail on the old code, and whether `ExtractLanded` or the `reportcli` path still reads anything unbounded for one slug."
  - "The `Root-Cause:` trailer: settle whether it names the defect the diff removes, and whether the commit message's two-minute and tag-count figures carry before and after figures from the current code."
---

Round 1 seed. The record's board entry is the only measuring stick, so scope checks run against its single idea: make `--extract` and the one-slug landed listing finish in seconds, with a test over an archive tag.
