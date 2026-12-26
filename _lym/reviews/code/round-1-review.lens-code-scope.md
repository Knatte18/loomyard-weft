```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, tracing each change in the diff to the goal points of the board entry.

The decision record alone is the answer key. It has no `Added after Discussion` entries and no `## Rulings`.

**Goal points**
- G1: an endpoint reading replaces the stored window at the same reset, lower or higher.
- G2: the endpoint reading is taken at the staleness age even while sessions run, with at most one request per account in that age.
- G3: between endpoint readings a status line raises the figure and never lowers it.
- G4: a session with no answer since the last endpoint reading never raises the figure.
- G5: with no usable token or a failing endpoint, today's behaviour stands.
- G6: a stored figure that is too high corrects itself at the first endpoint reading.
- G7: tests extend the existing tables and cover the drop, the idle session's old figure, and the reading taken while a session runs.
- G8: `doc.go` and the doc comments stay true.

**Changes and the decision each traces to**

| # | Change | Traces to |
|---|---|---|
| C1 | `mergeUsage` replaces at the same reset when the reading is the endpoint's (`accountstore.go:126-153`) | G1, G6 |
| C2 | `EndpointReadAt` field, its merge, and its stamp in `parseUsageAnswer` (`accountstore.go:47-49,133`, `selfreading.go:219`) | forced by C1 and C4 |
| C3 | `readingStale` looks at `SelfReadAt` alone (`selfreading.go:112-114`) | G2, G6 |
| C4 | `writeSessionUsage` drops a reading from a session with no answer since the endpoint's (`accountstore.go:166-173`) | G4 |
| C5 | `answeredSince` and `newestAnswerAt`, counting subagents and skipping entries with no input tokens (`activity.go:105-159`) | forced by C4; both are part of deciding "has had no answer" |
| C6 | `RecordStatusLine` calls `writeSessionUsage` and reuses one `transcript` variable (`accountverbs.go:399-409`) | forced by C4 |
| C7 | `TestMergeUsage` row, three `TestClaude_RecordStatusLine` rows, changed and new `TestClaude_SelfTakenReading` rows, and the `EndpointReadAt` expectation in `TestParseUsageAnswer_RecordedAnswers` | G7; the last is forced by C2 |
| C8 | `doc.go`, the file header and doc comments | G8 |
| C9 | `docs/reference/claude-accounts.md:462-468` | forced by C1, C3 and C4, which made the old passage stale |

**Decisions and the changes that build each**
- G1: C1, C2.
- G2: C3. The one-request limit still rests on the unchanged locked `SelfReadAt` mark (`selfreading.go:79-91`).
- G3: C1 leaves the higher-only rule in place for readings that are not the endpoint's (`accountstore.go:145`).
- G4: C4, C5, C6.
- G5: built by leaving code unchanged.
  - A failed request or an unusable token never sets `EndpointReadAt`, so a record with no endpoint reading takes status lines as before (`accountstore.go:168`).
  - After an earlier success, only sessions with no known answer since it are still held back. G4 asks for exactly that, with no exception for later failures, so I raise no scope finding.
- G6: C1 with C3. An existing record carries no `endpoint_read_at` and needs no step by hand.
- G7: C7 covers all three named cases in existing tables, with no new test function or file.
- G8: C8.

**Findings:** none. Every change traces to a goal point or is forced by one that does, and every goal point is built. The commit has no `Pattern-Departure:` trailer, and nothing in this trace needs one.

**Tool calls:** none. **Throwaway repositories:** none.
