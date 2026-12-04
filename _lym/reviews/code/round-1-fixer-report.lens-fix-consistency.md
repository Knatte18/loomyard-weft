```yaml
lens: fix-consistency
outcome: reported
```

Fork task: fix-consistency lens over the round's changes.

**Finding 1 — LOW**
- Changed text: `internal/farmlisten/state.go:108-113`, the reworded `FirstDialGrace` doc (F2), and its twin in `_lym/landing/summary.md:23`.
- The summary's Change section still says: "That grace is the farm server's longest wait between dials plus a margin for the handshake."
- The F2 fix reworded the code doc so the margin is one candidate's dial timeout, not a handshake margin. The summary now disagrees with the doc it describes.
- Evidence: a grep of `_lym/landing/summary.md` for "handshake" returns only line 23. The `state.go` doc now reads "the grace adds one candidate's dial timeout."
- The fixer edited the summary's Door line (F3) but left this sentence as it was.
- Suggested fix: reword the summary line to "plus one candidate's dial timeout".

Everything else agrees:
- Every `listenerLeaser{` construction site sets `now` (`farmchoice.go:404`, the integration test at line 206, and `farm_test.go`). The grep for sites without `now:` found none.
- The F3 `**Door:** one-way` change matches the review.
- The Tests section of the summary still describes the reworked test truthfully.

Tool calls (2):
1. One grep on `internal/farmlisten`, `farmserve/doc.go`, `farmroute.go`, `farmchoice.go` and the summary for "handshake" near "grace" or "dial". My context did not show the summary's line 23 or the other docs.
2. One grep for `listenerLeaser{` sites lacking `now:`, to confirm no twin was missed. My context held only the pre-edit grep.

I created no throwaway repositories.
