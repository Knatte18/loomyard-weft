```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the F1 and F2 change set against its surroundings.

**Sets left unchecked:** none.
- **F1:** `unrecordedBlockers` is the only production caller of `RunLanding`. `prepareParent` also reads `RunPastFinalize`, but it refuses nothing, so it needs no matching change.
- **F2:** the new table has every row the review named.

**Findings:**

1. **LOW.** Changed text: the new `TestParentSeams_RunLandingReadsTheStatusAndTheDriverLocks` in `internal/runpusher/seams_test.go`.
   - **Problem:** the file header no longer covers what the file holds.
   - **Evidence:** the header says the file "drives the real reads and the lock behind the pusher's start, and its restart episodes. The fake-driven tests of Start and Run leave these out." The new test drives the parent step's `RunLanding` read, which decides whether a parent push waits or is refused. That is not part of the pusher's start, and the fake that leaves it out is in the `settleParent` test.

The prose in `internal/runpusher/doc.go` and the comments on `RunLanding`, `settleParent` and `blocker` still agree with the new re-read.

Tool calls:
- `grep` for `RunLanding`, "still landing" and "unrecorded landing" across Go and Markdown files: my context only held searches within `internal/runpusher`.
- `Read` of `internal/runpusher/doc.go` lines 105-126: my context had never shown the package doc.
