---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/prreview/review_realgithub_test.go:32
    summary: The restore comment's fallback says to set realNumber to a new pull request's number, but the commands above it keep the literal 6 (refs/pull/6/head, gh pr reopen 6), so after the fallback they name the old pull request.
    fix: "In internal/prreview/review_realgithub_test.go, extend the comment line at :32 so it also tells the reader to replace 6 in the fetch and reopen commands above with the new number; for example: \"When it cannot be reopened, open a new one from the branch into main, set realNumber to its number and use that number in the commands above.\" Leave the constants unchanged."
---

The diff repoints `TestReview_RealGitHub` at PR #6 from `fixture/prreview` on `Knatte18/lym-test` and documents how to restore the fixture.
That is the change the record asks for, and the diff makes no other change.
The fixture's live state matches the record.
PR #6 is OPEN from `fixture/prreview` into `main`, titled as the record says, at head `536f1b90ad1a`.
The branch tip and `refs/pull/6/head` hold that same SHA.
`agentname.ValidateSlug` refuses a slash, so no run slug can take the branch's name.
The handler ran the test with `lym gate test --tier 4 ./internal/prreview -- -run TestReview_RealGitHub`, and it passed in 2.35s.
The commit message says the change is only a fixture move, which is accurate.
The change description's claims, door `two-way` and blast radius `tests` hold for a diff that changes one test file.

### [LOW] Restore commands keep the old number after the fallback

**Location:** `internal/prreview/review_realgithub_test.go:32`
**Issue:** Lines 28 and 31 spell out the pull request number 6.
Line 32's fallback tells the reader to open a new pull request and update `realNumber`, but says nothing about those commands.
After that fallback, the comment's restore commands point at a pull request the test no longer reads.

## Rejected

- Named-constant rule (PATTERN-code-conventions) on the comment's literal URL, branch and number: shell commands in a comment cannot refer to Go constants, and the code itself names each of them once, as a constant.
