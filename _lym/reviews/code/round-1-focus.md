---
round: 1
focus:
  - "internal/battenshed/land.go: does the wait for origin's branch to hold the prime's HEAD end at its bound, and does it treat git off or pushes off as held, as the commit message says? Check every failure path of the push-now request and of the origin read."
  - "internal/battenshed/land.go: the deploy retry after a refusal. Does it retry only when origin still lacks the tip, exactly once, and surface any other deploy failure unchanged?"
  - "internal/battencli/land.go and internal/fabricengine/warpforward.go: what do the new wiring and the warp-forward addition change beyond the board entry's idea? Check scope against the entry."
  - "internal/landingshed/verifygate.go: when recordFailure cannot write a record, is the earlier landing failure record removed, and does removal fail safely when no earlier record exists or the removal itself errors?"
  - "internal/landingshed/fixerrun.go, finalize.go and parentalign.go: does every spent halt take its log path from the verify result just judged, never from the record on disk? Look for a remaining read of the record on a halt path."
  - "internal/landingshed/fixerrun.go: the halt text for a gate call that ran no tier. Is the condition detected from the log reliably, and does the new way forward fit that case without misfiring on an ordinary test failure?"
  - "Commit trailers: does each Root-Cause trailer name the defect its diff removes, and does any claim in the commit messages go beyond what the diff shows?"
  - "Tests in battenshed/land_test.go and landingshed/*_test.go: are they few and broad, and does any assertion widen or remove a check that existed at the review base?"
  - "Docs: do the doc.go changes in battenshed, landingshed and verifytree match the new behavior, and do any new or changed comments name the tooling that wrote the change?"
---

Seed focus from the board entry's two parts: the Land wait-for-push, and the stale halt log. The entry's Scope, Decisions and Acceptance sections are empty, so the entry text is the measuring stick.
