---
round: 2
focus:
  - "internal/fabricengine/housekeeping.go, ExpireOriginArchiveTags and dateOriginArchiveTags: is every git command that takes a variable-length list of SHAs or refs bounded to Windows' 32,767-character command line, and when one fetch fails, which tags are dated, kept or deleted?"
  - "internal/fabricengine/housekeeping.go, ExpireOriginArchiveTags, with internal/gitrepo/tagdelete.go, DeleteRemoteTagsLeased: does each delete lease expect the value origin's ref actually holds, lightweight and annotated tags alike, and how many git processes does a first expiry of about 2000 tags start?"
  - "The push round, runPushRound, and its per-push ref cap maxRefsPerPush: when one remote's queue is split across several pushes, does every queued ref get its own correct outcome, including when one push fails or is interrupted?"
  - "Do these texts match what the code now does: pattern/PATTERN-pair-remote.md, internal/runpusher/doc.go, the Store housekeeping section of pattern/PATTERN-fabric-boundary.md, docs/overview.md on archive tags and the prime dobby's daily jobs, the doc comment on Important in internal/hubevents/importance.go, and the Merge danger and What changes sections of _lym/landing/summary.md?"
---

These are the places where the change carries the most risk or has text that depends on the code's behaviour.
