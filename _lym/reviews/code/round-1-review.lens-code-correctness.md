```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I stepped through each function and branch the diff changes with concrete inputs.

**Functions and branches, the case I ran, and the result:**

- `listBoardHistory` (boardhistory.go:57): floor zero; floor later than every commit, so only the prior commit is listed; an empty board. In each case it lists the commits and reads none, and `before` is set as the old code set it. Correct.
- `readNext` (boardhistory.go:87): no unread commits returns false. A `boardTasksAt` error returns the error and leaves the commit in `unread`, so no state is half-applied. A commit with no board adds an empty commit. Correct.
- `readRest` (boardhistory.go:103): called when nothing is left returns nil; an error mid-way propagates. Correct.
- `doneAfter` (boardhistory.go:213), all correct:
  - A done span that starts before the opening and continues: the read spans give the first index after the opening, the same as the old whole-history scan.
  - A slug never done after the opening: it reads to the end and returns false, as the old code did.
  - Board commit times out of order: it reads oldest first by index, and each newly read index is checked as it is added. So the first qualifying index matches the old span scan.
  - A read error is returned, not swallowed.
  - A call after `readRest` uses only the spans. `readOlderLabels` never touches `times` or `done`.
- `windowCommit` (landings.go:506), all correct:
  - An empty chain returns -1 with no board read, which equals the old result: no claim.
  - No close found returns -1, as the old `continue` did.
  - A non-sorted chain with a commit past the close: the loop goes on past it, like the old `continue`.
  - A commit at exactly the close is claimed, since `!After`.
  - A `doneAfter` error propagates through `claim`, then `joinTime`, then `readLandings`.
- `mayClaim` (landings.go:531), all correct:
  - `target` 0 checks only that the target is not before the opening.
  - An earlier unclaimed commit with time equal to the target's returns false, which is right because any close at or after the target reaches it first.
  - Exact-claimed or absorbed earlier commits are ignored, as `windowCommit` ignores them.
  - It is a necessary condition, so it gives no false negative against the same chain.
- `joinTime` with no `joinSlug` (landings.go:450): every owner is mapped and the claim order is sorted. It gives the same claims and holder order as the old loop, because time claims never block one another. Correct.
- `joinTime` with `joinSlug`: the listed slug's claims do not depend on other owners. Every other owner that really claims a focus index passes `mayClaim`, and its `windowCommit` reads the same chain and board as the all-slug case. So whether the listed slug is mapped matches a report with no `joinSlug` over the same `Since`. The holder order inside a clash finding differs, but `ListLanded` reads no findings. Correct.
- `readLandings` (landings.go:172-186): without `joinOnly`, `readRest` runs before `slugsLackingLabels` and `labelsAt` (the freshness step reads only Kind), so the reads and output are unchanged. Correct.
- `assemble` with `joinOnly` (landings.go:571-578): Kind is `other` and the "no board commit holds an entry" finding is dropped. Kind's readers are `judgeFreshness` (gated on `!joinOnly`) and `weeks.go:250`. `ListLanded` reads only each landing's Tag, Commit and Committed. No reader the caller uses loses anything. Correct.
- The new `TestListLanded` row, traced: `other`'s window gives `mayClaim(other, L1)` false because O1@15 comes earlier, so `late` is never read and L1 maps to `derived`. The full listing gives the same result. Correct.

**Findings:**

1. **LOW, design** — internal/reportengine/landed.go:67-68 and internal/reportengine/doc.go:212-215, with the same claim in the change description. The added doc text says a one-slug listing gives each run "the landing a listing of every slug gives it". That is not true when another slug's pair opened before the chain's start.
   - Case: the listed slug D has `Since`=100, so the chain starts at 76. Another slug O has its pair opened at 10, its checkpoint at 20, its landing O1 at 30 and its tag at 150. O's tag is selected (runs.go:155 filters only by `Since`), and its exact join is not found. So `pairOpened`=10 moves `checkpointFloor` back, and O's window opens at 20. D has its checkpoint at 110, landing L1 at 120, and reads done at 130; O reads done at 200.
   - The full listing maps O→O1 and D→L1.
   - The one-slug chain lacks O1. So `mayClaim(O, L1)` is true, O also claims L1, and D is left with "no landing commit joins the tag".
   - The divergence predates the diff: the old `joinTime` mapped O to L1 the same way. It is a third mis-join beside the two that `c5686f971` names, and the new doc text claims agreement without excepting it. Evidence: landings.go:162, 212-223, 414-425 and 531-545, and runs.go:155.
   - Fix: limit the claim to "over the same parent walk" or name this case. Or bound `mayClaim` to report a possible claim when the owner's opening lies before the chain's first commit.

No error is swallowed on any failure path I traced. No state is left inconsistent: `readNext` trims `unread` only after a successful read.

Tool calls:
- grep for `.board`/Kind readers and for tag selection in runs.go. My context lacked the readers of Landing.Kind and whether other slugs' tags are selected under a one-slug listing.

I created no throwaway repositories.
