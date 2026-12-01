```yaml
lens: code-scope
outcome: reported
```

Task: map each change in the diff to the board entry's goal points (the `code-scope` lens).

**Decisions.** The record has the board entry alone and no `Added after Discussion` entries.
- **G1:** stop the overview poll from listing and judging every run, then judging each run again for what it owes. Instead, draw from what the dobby already read and recorded.
- **G2:** read without acting. A display pane, and `lym beam status`, which says it starts nothing, start no pusher and settle no code tip.

**Changes → decision**
- **C1 – The dobby records its listing → G1** ("what the dobby already read and recorded").
  Covers `internal/dobbyengine/listing.go` (new), `geometry.go` (`ListingFileName`, `ListingPath`), `internal/hubgeom/dobbygeom.go` (`ListingPath`), the `loop.go` daemon fields, the `recordListing` call in `passes.go` drivePasses, and the new bullet in `doc.go`.
- **C2 – ViewRun gains `PushOwed`, `PushOwedError`, `CodeTipOwed` and `CodeTipMachine`, and BuildView fills them → G1** (removes the second judgment of each run).
  Covers `internal/dobbyengine/view.go`. The new keys in `lym beam status`'s JSON follow from `ViewRun` being that JSON's type, so they are forced, not extra scope.
- **C3 – `DobbyViewReader.runs` draws a live dobby's runs from the listing record and probes each driver lock again → G1.**
  Covers `internal/battencli/dobbyreads.go:857-878`.
- **C4 – `readDobbyRuns` and `dobbyRunViews` with nil `runActs`, so the read path starts no pusher and settles no code tip → G2.**
  Covers `dobbyreads.go:276-293` and `:323-329`, the `acts != nil` guard at `dobbyreads.go:460`, and the Read doc comment "acts on no run".
- **C5 – `DobbyRunCells` takes the Owes cell from the view run (`runOwes`) and drops the verdict seam that called `pairteardown.ReadRun` → G1** (the second judgment the entry names).
  Covers `internal/battencli/overview.go`.
- **C6 – The `cli.go` file-header lines on `DobbyRuns` and `DobbyViewReader` → forced by C3 and C4.**
- **C7 – Tests → forced by C1, C2, C3 and C5.**
  `TestDrivePasses_RecordsTheListingItRead`, the `TestBuildView` row, `TestDobbyViewReader_DrawsALiveDobbysRunsFromItsListing`, and the `overview_test.go` edits that drop `actVerdict` and the `cells.verdict` seam.
- **C8 – Commit 94e7f47e2 rewraps comment lines → forced by the comment-lint rules on C1–C6's comments.**

**Decision → changes**
- **G1:** C1, C2, C3 and C5. A dobby that is not live still has its runs read and judged once a poll (C4's path). That cannot be avoided, because there is no listing to draw from, and the second judgment is gone on every path.
- **G2:** C4 for the not-live path. C3 for the live path, which only reads `listing.json` and probes locks.

**Findings:** none. Every change traces to G1 or G2 or is forced by one that does, and both goal points are built.

Tool calls: none.
