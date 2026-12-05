---
round: 2
focus:
  - "internal/dobbyengine/reportflush.go unreportedEvents and internal/battencli/dobbyreads.go DobbyTasks: does the scope by the run's board parent use a value production fills for every started and landed entry, and does the test fixture hold what production fills?"
  - "internal/landingshed/finalize.go configChangeNotice and its unnamedBeamKeys: do beam.orch_wake_batched and beam.report_batch_min, both operator-only under the set-triage-keys settlement row, stay out of the notice that asks the orch to re-apply a changed key?"
  - "internal/dobbyengine/parked.go noticeParkResumeCap and internal/dobbyengine/gatehold.go: does every run event the dobby sends carry a class and a delivery as docs/overview.md and internal/dobbyengine/doc.go claim, or do those claims name only the lines that do?"
  - "internal/dobbyengine/reportflush_test.go TestReportFlush_LandingDelivery and landnotice.go: does a test catch a batched landing whose append fails and is not posted at once, and an unlanded run's hand-back line or a motif run's Sketch line batched at full?"
  - "internal/dobbyengine/landnotice.go rememberRuns and settleLandNotices: does the class recorded for a Sketch line and for a memory an older binary wrote match the decision's class table, where a run that ended without landing is a hand-back?"
  - "internal/dobbyengine/reportflush.go reportFlush: does a beam.yaml load failure leave a trace through d.reportFailures like the flush's other failures?"
  - "pattern/PATTERN-hub-events.md section Never fails its verb and _lym/landing/summary.md Merge danger: do they match the diff, which makes hubevents.Recorder.Append return its error and changes the settlement table the orch's autonomy text renders?"
---

Round 2 reviews the whole range again; the entries name the places round 1 found wanting so the fixes are checked.
