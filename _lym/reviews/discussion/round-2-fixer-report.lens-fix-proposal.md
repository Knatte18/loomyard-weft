```yaml
lens: fix-proposal
outcome: reported
```

Checked the reviewer's proposals for F1–F6 by building cases against them. One proposal causes a breakage; another goes further than the old design without saying so.

1. MEDIUM. Changed text: the new D14 bullet "It promotes a note only when its `issues` are the ones the latest `[dobby triage]` line for it names; a note whose `issues` have grown since waits for the line that lists it again." It also touches the AC D14 review line.
   This contradicts D14's bundle bullet in the same list. That bullet folds the other notes into the kept one with `lym board merge`, then promotes the kept note. The merge carries the folded notes' issues into the kept note, so its `issues` are no longer the ones the triage line named for it. The new rule then forbids the promotion that the bundle bullet orders.
   Case: notes A (#10) and B (#11) are listed in one triage line. The orch merges B into A, so A's `issues` become [10, 11]. A no longer matches what the line named for it, so the orch must wait. D13 then sees a mailed note whose `issues` grew and lists A again. Every bundle needs an extra triage round trip, and nothing in D14 tells the orch about it.
   Evidence: `internal/boardengine/store.go:1360-1362`, where `MergeTasks` sets `incoming.Issues = s.carriedIssues(incoming.Issues, removeSlugs)`.
   A fix: compare A's issues against the union of the issues the latest lines named for the kept note and for every note merged into it.

2. LOW. Changed text: D13 "A note enters the seen set once its send succeeds, or once a pass finds its beam not at `full`", plus the matching Auto-mode assumption.
   Case: a bug note is filed while its beam resolves to `true`. A triage pass sees it and adds it to the seen set. The operator later sets that beam to `full`. The note is never mailed.
   Under the old design a note was marked only once its send succeeded, so it would have been mailed after the switch. The seen-set proposal drops this case and the record doesn't say so. Nothing in the record says a note filed under `true` stays the operator's.
   Evidence: the old D13 line "A note is marked as mailed only once the send succeeds"; the new text adds a note to the set on a non-`full` pass.

No findings against the F1, F2, F5 or F6 proposals.

Tool calls:
- grep of `internal/boardengine` for the merge implementation and its handling of `Issues`: my context didn't show how `lym board merge` treats the kept entry's `issues`.
- grep of `MergeTasks` in `internal/boardengine/store.go` for its issues lines: the first grep only located the file.
