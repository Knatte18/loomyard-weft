---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "Card 3 now creates the tier1 TestParentAsks_KeptCopiesAcrossProcesses in a new tier1 file and edits internal/burlerengine#TestMain to run the child body when the environment variable is set; the tier0 TestParentAsks_KeptCopies keeps only in-process rows. TestMain sits in testmain_test.go, which holds no test function, so tierpurity never scans it; the re-exec of os.Args[0] has a precedent in internal/fabriccli/cleanhub_integration_test.go and the helper-role dispatch that PATTERN-test-speed and PATTERN-test-isolation require."
  - id: F2
    status: resolved
    answer: "Card 7 edits internal/testkit/envkit#nilLegal and names Landing.FindLanding, Landing.CommitTime and Landing.IndexRowBase. NilSeams skips exactly the paths nilLegal lists, and the existing Landing.* entries show the path form is right."
  - id: F3
    status: withdrawn
    answer: "The rebuttal holds. joinQueue writes the queue entry before the gate and only pushParent's Done path removes it, so a halted run keeps its entry. On resume, actOnOutcome (internal/landingshed/finalize_queue.go) answers queueHeld for a held parent before it reads the entry's outcome, and landHeld runs no gate. The unlocked merge also returns at once on a held parent (internal/landingshed/finalize.go). A hand squash placed before the gate pass therefore runs no gate, so halt, squash, resume is the only order a queued landing can take. keepOutOfBatches runs only on the fixer paths, not on this one."
  - id: F4
    status: resolved
    answer: "Protected-branch refusal is out of scope for the index row. Card 7 lists no protected-refusal row in TestFinalize_IndexRowOverRealParents and states the accepted gap, and no re-settle step is planned."
  - id: F5
    status: resolved
    answer: "Card 3's keepParentAsks copies a done ask's report only when the live file exists, and a done ask whose live report is gone keeps the copy that stands. The shedadapters re-ask row passes: the answer wrote the copy, RecordParentAsk then skips the missing live report. The burlerengine gate row passes: EndParentAsk on a done ask returns unchanged without keeping, and ReadParentReport still errors on the missing path. The ImpactSummary is corrected."
  - id: F6
    status: resolved
    answer: "Fixed differently, and the card's reasoning is sound. The list ends, inclusive, at the first first-parent commit that base reaches, so IsAncestor spawns follow the commits the parent gained since the fork. A commit below that boundary can qualify only by equalling keptTip, which makes the boundary commit itself qualify, so nothing is lost. The card says the in-process Log read still walks the whole history and spawns nothing."
  - id: F7
    status: resolved
    answer: "Card 9 lists internal/reportcli/doc.go under Edit and states that its verb list adds lym report landed with its flags; that doc holds such a list."
  - id: F8
    status: resolved
    answer: "Card 1 extends docs/overview.md, which holds the artifacts table and the records-repository exclude passage."
  - id: F9
    status: resolved
    answer: "Cards 1 and 2 list internal/shedrun/doc.go under Edit, and card 2 carries an ImpactSummary."
  - id: F10
    status: resolved
    answer: "Card 5's TestClient_Calls bullet states that it adds under 0.05 s to a tier0 run."
---

No new findings.

## Rejected

- Card 3's tier0 rows spawn nothing: the child-process test is tier1, and `cmd/lym/tierpurity_test.go` scans only files that hold a test function and name tier 0.
- Card 3's rule against every caller of `RecordParentAsk` and `ParentReviewFilesOf` in `internal/shedadapters`, `internal/burlerengine`, `internal/driftengine` and `internal/loomcli`: none breaks. `ParentReviewFiles` stays comparable, which `driftwiring_test.go` needs for its `seat.Files != want` check.
- The plan tier0 budget in `00-overview.md` sums to about 1.3 s against the 60 s budget, and every card that widens a tier0 test states its estimate.
