```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the change set's agreement with its surroundings. This is read-only, and I created no throwaway repositories.

Findings (the F2 and F4 sets are checked; the F1 and F3 caller sets are listed below as unchecked):

- **LOW** — `internal/pairteardown/claim.go:1-2` (twin of the F4 doc fix)
  - The header still reads "a landed run's entry is marked done, and an abandoned run's claim is cleared".
  - The fix reworded `doc.go`'s "Board claim" paragraph to add "and so is a review pair's whose subject is gone". The file that implements that settlement kept the old wording.
  - This is the same "landed only" claim F4 asked to correct.
- **LOW** — `pattern/PATTERN-pair-remote.md:155-156` (twin of the F4 doc fix)
  - The rule text reads "After a successful removal the composite settles the pair's board entry: a landed run's entry is marked done and an abandoned run's claim is cleared".
  - This is the same stale landed-only statement. The fix edited line 128-131 of the same file and left this one.
- Covered, no finding:
  - **F2:** `PATTERN-pair-remote.md:128-132` is the only list of leftover kinds in the pattern or docs. `leftover.go:86-91` already names the halted review.
  - **F4:** The other "landed" mentions in `internal/dobbyengine` and the other packages describe real landings, so they are correct as written.

Findings whose set I left unchecked:
- **F1 and F3:** I did not search for other callers that build a `pairteardown.Request` for a leftover pair. I only confirmed that `LeftoverHaltedReview` is set in `dobbydeps.go:801-803`.
- **F1 and F3:** I did not check whether `tearDownLeftover`'s own doc (`dobbydeps.go:769-776`) should name the new `RefuseWhenBusy` refusal and the logged warning.

Calls made:
1. `grep` for "landed" wording in the `.go` and `.md` files under `internal`, `pattern` and `docs`, to find the siblings of F4's reworded docs. My context held only the files the fixer edited.
2. `grep` for `LeftoverHaltedReview` and the leftover-list phrasing in the whole tree, to find the other sites of F2's set.
3. `sed` of `claim.go:1-12`, `PATTERN-pair-remote.md:152-158`, `leftover.go:82-92` and `removal.go:30-40`, to read the sibling texts the greps surfaced. None of them was in my context.
