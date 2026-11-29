---
round: 1
focus:
  - "internal/fabricengine/originreads.go, readCodeTipAt and readCodeTipFromHistory: list every input of a CodeTipReading and of its error, including what is read through prime, the working tree, config or the object store, and settle whether any can change while the records tip and origin's code tip both stay put, or is missing from codeTipKey."
  - "originreads.go and warpforward.go: settle what a long-lived process answers when objects, shallow boundaries, replace refs, worktree removal and re-creation, or a slug's reuse change the true answer without moving the keyed SHAs, including whether a negative answer (Missing true, held false) can be kept after it stops being true."
  - "Callers of OriginCodeTip and HeadContains, including internal/pairteardown and the running-revision check in warpforward.go: does any act destructively or need a fresh read that a kept answer would defeat, and do callers asking different shas of one worktree path displace each other's single entry so the saving is lost?"
  - "HeadContains: settle whether HEAD read through CurrentSHA and the walk inside gitrepo's HeadContains agree on every path, including a HEAD that moves and moves back, a detached or unborn HEAD, and an invalid or unknown sha."
  - "gitrepo LogQuery.MessageFilter and lastTransitionCommit: settle whether results and errors match the previous full-history behaviour on both walk paths, with Since, PathPrefix and Limit combined, and on a history with an unreadable or missing older commit; check that the doc comments state what the walk does."
  - "Measure the diff against the board entry's expectation that a poll where nothing changed costs almost nothing: which per-frame reads in the overview still walk history or open git handles on unmoved refs, and was the profiling the entry asks for done and borne out?"
  - "_lym/landing/summary.md and the commit messages: check each claim against the code, including the read counts, the claim that remaining reads are file reads, whether claims of improvement carry before and after figures from the current code, the Root-Cause trailer, and the Merge danger door and blast radius against every reader of the changed functions."
  - "The new tests: does each fail if its behaviour is removed, and which added behaviours have no coverage, such as a moved records tip, a moved origin tip, a moved HEAD, a different sha, or the walk actually ending early under a Limit?"
  - "PATTERN.md and pattern/: does the process-wide mutable cache or the new gitrepo query field break an entry, or call for a doc the repository's rules name for this kind of change?"
---

Seed focus for round 1, drawn from the board entry and the diff of the review range.
The change keeps answers in process-wide caches keyed by commit SHAs,
so the main risk is an answer that depends on something outside its key.
