---
round: 2
entries:
  - key: rank9-ships-without-launch-check-rank3-unchecked
    status: closed
    finding: F1
    reason: "1a1d0e0cb removes IncludeGitInstructions from settingsDoc and its doc.go paragraph, leaving internal/shuttleengine/claudeengine with no diff against merge base ef04c72ea (golden included); report.md and docs/research/README.md now name ranks 2, 4, 6 to 8, 10 and 12 made with ranks 3 and 9 waiting on a launch, and _lym/landing/summary.md lists rank 9 only under Design decisions as left out beside rank 3, with no settings-test claim"
---
