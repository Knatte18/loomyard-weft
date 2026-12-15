```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the functions and branches the diff adds or changes.

**List: each branch, the case run, the result**

`vettingOutdated` (`internal/boardengine/intake.go:148`)
- Vetted 1, now 2: "the newest 1 came after the vetting", way forward is to read the new comments. Correct.
- Vetted 3, now 2: "some were deleted since the vetting", way forward is to read the issue again. Correct.
- Vetted 0, now 1: newest 1. Correct.
- Vetted 3, then one deleted and two added, now 4: says "the newest 1", but two are unread. **Not correct, F1.**
- Vetted -1, now 1: refused, but says "the newest 2 came after the vetting" of an issue holding 1. **Message wrong, F2.**

`Store.importIssue`
- Untrusted, nil count: `WaitsForVetting`. Correct.
- Untrusted, count 0, issue holds 0 (outsider wrote only the body): imported. Correct, since the pointer keeps 0 distinct from absent.
- Untrusted, count equal: imported. Correct.
- Trusted, nil count: both checks are skipped, so the import behaves as before. Correct.
- Trusted, count differs: refused, as the change description states. Correct.
- Already recorded, count stale because of lym's own pointer comment: no-op before the comparison. Correct.
- Closed issue or pull request with a count: refused earlier with its own message. Correct.
- Any refusal: returns an error from inside the critical section before the save, so nothing is written. Correct.

`Board.ImportIssue`
- Intake strand with count 0: non-nil, so it is refused before the lock. Correct.
- Operator (empty strand name) or orch: passes to the store. Correct.

`WaitsForVetting`
- Number 19: names the new key and what it holds. Correct.

`inboxIssue`
- Nil comments: count 0, nothing carried. Correct.
- One comment plus one import pointer: count 2, one carried, the same total GitHub holds. Correct.

`intakeImport` decode
- Key absent or `null`: pointer stays nil, so not vetted. Correct.
- `2.5`, `"2"` or `true`: `invalid "vetted_comments"` error before any GitHub read. Correct.
- The old `"vetted":true`: unknown-field refusal. Correct.
- `ReadIssue` fails, on any comment page included: refused with nothing written, so a partial count is never compared. Correct.

Changed tests
- Traced the mismatch rows, the matching import, the strand's refused vetting, the two zero-count guard cases and the GitHub pinned-issue record (`new(1)` against a thread checked to hold one comment). `new(<value>)` is valid under `go 1.26`. Correct by reading; I ran no test.

**Findings**

**F1. LOW, design, `internal/boardengine/intake.go:150-152`**
- Summary: the refusal states the count difference as the number of new comments, which is too low when a comment was also deleted.
- Case: the operator vets 3 comments, then one is deleted and two are added. The fresh read finds 4, and the refusal says "the newest 1 came after the vetting" and "the operator reads the new comments". An operator who follows it reads one, passes 4, and the other unread comment lands on the board.
- Mitigation: the same message also asks for a vetting of "the issue as it now stands", and the case needs a deletion between the two reads.
- Fix: word it as "at least the newest %d".
- Evidence: `internal/boardengine/intake.go:148-157`; the final comparison at `:177`.

**F2. NIT, design, `internal/boardengine/intake.go:150-152`**
- Summary: a negative `vetted_comments` is refused with an impossible message.
- Case: `"vetted_comments":-1` on an issue with 1 comment gives "holds 1 comments and the operator vetted it with -1, so the newest 2 came after the vetting". No wrong import results.
- Fix: refuse a negative number where the payload is decoded, or leave it.
- Evidence: `internal/boardengine/intake.go:150-156`; `internal/boardcli/intake.go:474-482` decodes with no range check.

Tool calls: none. Throwaway repositories: none.
