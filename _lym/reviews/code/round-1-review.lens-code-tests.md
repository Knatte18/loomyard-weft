```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens on the diff's tests.

**Each critical behaviour and the test that pins it:**
- **A merge's event wording and its entry.** `TestBoardWritesRecordEvents` pins `created T2 merged-task (task); merged B1 my-note into merged-task` (`internal/boardengine/events_test.go:166`). Its loop compares handle and slug field by field, so the `T2`/`merged-task` entry is pinned too. That also covers the `mergeResult` re-read in `boardCriticalSectionRollingBack` (`board.go:197-199`): without it the handle would be empty.
- **`MergesInWriteText` reading back what the writer emits.** Pinned by the same test at `events_test.go:104-106`, with literal `my-note` and `merged-task`. It parses `want[3].what`, which the loop above already proved equal to the recorded text.
- **The digest joining a merged note's events to the entry it was folded into.** `TestComputeDigest`, `wantEpsilon` (`digest_test.go`, diff lines 108-109 and 126-128). Both `note-a` events land in `epsilon`'s group, and the expected values are literals.
- **A gone entry's group showing no reused handle.** `TestComputeDigest`, `wantGone = group("", "gone", "", nil)`, where `T3` is held by `gamma` on the board.
- **A done entry's group showing no handle.** `TestComputeDigest`, `wantBeta = group("", "beta", "Beta", nil)`.
- **Non-merge writes still naming the one entry they touched.** Pinned by the existing rows of `TestBoardWritesRecordEvents` (`events_test.go:163-164`).
- **A merged slug that a later rename or merge carries on to a final slug** (`digest.go:202-210`). No test. This misgroups lines in a report, which lands no wrong code and loses no data, so under the lens rule it is not a finding.
- **A merge that removes nothing and still names the upserted entry** (`events.go:221-223`). No test. Same reasoning: a report misattribution, not critical, so not a finding. The correctness of that branch belongs to the code-correctness lens.

**Findings:** none. Every new case is a row or an assertion in an existing broad test (`TestBoardWritesRecordEvents`, `TestComputeDigest`). The diff adds no narrow test, no prose assertion and no tautological expected value, and it loosens no assertion. The replaced expectations (`T2` to `""` for beta, `T3` to `""` for gone) follow the behaviour the goal asks for.

I created no throwaway repository.

Tool calls:
1. Listed the digest test files and grepped them for handle assertions, to find any test outside `digest_test.go` that asserts a group's handle. The manifest did not list the digest tests in `reportengine` and `reportcli`.
