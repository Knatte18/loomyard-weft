---
round: 1
focus:
  - "internal/shuttleengine/claudeengine/sessionname.go, latestTitle and continuesIn: does the kept scan give the same answer as a whole read across every transcript change (unterminated last line, one that parses before its newline arrives, empty file, head shorter than transcriptHeadBytes then grown, rewrite under the same inode with an unchanged head, change between stat and read, read error part way)?"
  - "sessionname.go, load and store with transcriptNameScans: who calls SessionNameDrift concurrently, and can overlapping calls on one path, or the shared head slice, leave a wrong or stale scan?"
  - "Does the engine instance that holds nameScans live across watchdog ticks on every production path that checks names, and does any such path build a Claude without New or NewFromConfig? Does this meet the board entry's aim of no longer reading each live transcript whole on every check?"
  - "internal/shuttleengine/claudeengine/audit.go, decodeTranscriptLines: is forEachTranscriptLine unchanged for its other callers, and is the consumed byte count right for blank, undecodable, unterminated and errored reads?"
  - "sessionname_test.go, TestSessionNameDrift_FollowsAGrowingTranscript: for each behavior the diff adds (head comparison, different-file check, shorter-file check, unterminated line not folded into the scan), would a step fail if that behavior were removed, on any file system?"
  - "Commit messages of the range against the rubric's root-cause bullet: does the board entry ask to fix a bug, and what trailers do the commits carry?"
  - "_lym/landing/summary.md: check each claim against the diff, including the stated cost of checking an unchanged transcript, the bound on what a scan holds and how many scans accumulate, the behavior of a Claude without a constructor, and the Merge danger door and blast radius."
  - "docs/research/hub-services-cpu-profile.md and any other repository doc or comment describing how the name check reads transcripts: does the diff leave a statement or measured figure about the changed case stale, and does any repository constraints document require a doc to land with this change?"
---

Round 1 seed.
The change is small, so the weight is on the incremental-read state: whether it can diverge from a whole read, and whether the test pins each way it guards against that.
The decision record holds the board entry alone, with no added entries.
