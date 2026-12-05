```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each critical behaviour the diff adds, find the test that pins it, and flag redundant or narrow tests.

**Critical behaviour → pinning test**

1. The report mark advances only after a successful post, and a failed post is listed by the next flush → `TestReportFlush_LandingDelivery/AFailedPostIsListedByTheNextFlush` (reportflush_test.go:206). Pinned.
2. A line another machine stamped before the last flush, merged by replay, is listed exactly once → `TestReportFlush_AtFullTheDefaultKeysBatchIntoOneMailPerInterval` (reportflush_test.go:158-178). The extra tick after the replay mail shows no second listing. Pinned.
3. At full with the default keys, two landings and two lym-settle events give no notice and one mail → same test (reportflush_test.go:149-176). Pinned.
4. The flush leaves out events of another beam's run → same test (reportflush_test.go:139-140, 167-175). It is pinned only through a fixture that sets `Parent` on running tasks (reportflush_test.go:87-89). Production `DobbyTasks` fills `Parent` only for released tasks (internal/battencli/dobbyreads.go:717-723). So the board-parent branch this test pins is never taken in production. That is the handler's design question; the test does not pin what production does.
5. An empty key and the `halts` level post every landing at once, and a run at full beside a run at halts is batched alone → `TestReportFlush_LandingDelivery` rows (reportflush_test.go:203-205). Pinned.
6. `beam.orch_wake_batched` refuses `hand-back` and `chase`, and `report_batch_min` must be at least 1 → `TestLoadConfig` rows (config_test.go diff lines 83-85). Pinned.
7. `Recorder.Append` returns the error of a lock it could not take → `TestRecorderAppends` (hubevents_test.go:165). Pinned.
8. The new JSON keys round-trip, and a line without them reads with them empty → `TestEventJSONKeepsUnknownKeys` rows (hubevents_test.go:236-254). Pinned.
9. The halt event is tagged hand-back with delivery wake → `TestRecordEvents_DobbyActs` (events_test.go:112-113). Pinned.
10. A landing whose batched append fails keeps the notice owed and posts it at once (landnotice.go:185-200, `batchEvent` returning false) → **none**. Every report test uses a recorder that succeeds (reportflush_test.go:59-64), and no test makes `RecordEvents` fail under a batching config. A break here loses the landing notice.
11. A run that ended without landing (a hand-back), and a motif run's Sketch line, always wake the orch even at full when `landing` is listed (landnotice.go:185, `landNoticeClass` and `note.Sketch`) → **none**. The existing `landnotice_test.go` rows (`unlanded`, `landedMotif`, lines 48, 56-58, 105-107) wire no `Report` seam and no level, so batching never applies there. The report tests use only landed, non-motif runs. A break would hold a halted run's hand-back in the batch, which the record's added entry forbids.

**Findings**

- **MEDIUM** · design · `internal/dobbyengine/reportflush_test.go` — No test pins that a landing whose batched append fails still posts at once and stays owed until then. A break silently drops the landing notice.
  - Evidence: landnotice.go:185-189 (drop only on a successful batch); reportflush_test.go:59-64 (the recorder never fails).
  - Fix: add a row to `TestReportFlush_LandingDelivery` whose recorder fails the append and expects both landings in `wantNotices`.
- **MEDIUM** · design · `internal/dobbyengine/reportflush_test.go` — No test pins that, at full with `landing` listed, an unlanded run's line (class hand-back) and a motif run's Sketch line still post at once.
  - Evidence: landnotice.go:185 and landNoticeClass; landnotice_test.go:48, 56-58 (no `Report` seam or level wired); reportflush_test.go:116-118 (landed, non-motif runs only).
  - Fix: add rows to `TestReportFlush_LandingDelivery`, or a batching-config variant in `landnotice_test.go`'s table, for an unlanded run and a landed motif run at full, each expecting its line in `wantNotices`.
- **LOW** · consistency · `internal/dobbyengine/reportflush_test.go:87-89` — The harness sets `Parent` on running tasks, which production never does (internal/battencli/dobbyreads.go:717-723, starts.go `TaskView.Parent` "read for released tasks"). The scope assertion therefore passes on a path the real dobby never takes.
  - Fix: build the fixture the way `DobbyTasks` does, or move the scope check to where the parent is really read. Handler: this overlaps the production scoping defect.

No redundant tests found. The two new report tests cover different behaviours: the acceptance scenario, and the delivery table. Config and hubevents cases went in as rows of the existing table tests, not as new tests.

Tool calls:
1. Searched the `internal/dobbyengine` tests (outside `reportflush_test.go`) for the class, delivery, Report-seam, Sketch and unlanded fixtures, to learn whether any existing test runs the landing notice under a batching config. The manifest had not read those test files.

No throwaway repository was created.
