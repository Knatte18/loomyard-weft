---
round: 1
entries:
  - key: kept-description-duplicates-committed-summary
    status: closed
    finding: F1
    reason: "851c9e29d removes keepDescription, KeepDescription, KeptDescriptionRel and their doc lines, restores recordLanding's early return, drops the kept-description test assertions, and sets RunView.ChangeDescription in battencli/dobbyreads.go from LandingDirRel()/summaryparser.FileName; landNoticeLine (refined in e72f9dc5f) names that path and the lym report landed --extract verb, TestLandNotices rows match, summary.md and the Root-Cause trailer name the real defect, and go vet passes on the touched packages"
---
