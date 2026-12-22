---
round: 1
focus:
  - "Unpriced-model warning, coverage: the record asks for a visible warning where costs are reported. Settle which surfaces report costs (the report cost JSON and markdown, the hub view in internal/viewcli/costs.go, raddle and any other reader of CostUSD or UnpricedSessions) and whether each that should warn does."
  - "Unpriced-model warning, population: internal/reportengine/cost.go builds Warnings from ByModel, the split over landed runs, while Days and Unpriced count every run read. Settle whether a model without a price whose sessions are only in runs not yet landed, or outside the split, gets a warning."
  - "Resumed session start: trace every path that launches with Spec.ResumeSessionID set or rewrites a run record's SessionID (crashresume.go, relaunch.go, both branches of accountrelaunch.go, internal/landingshed/prsession.go, internal/loomshed/samplersession.go, internal/strandbroker/client.go) and settle whether each keeps the session's first start, including a resume with no ResumeRunDir or with a predecessor run directory already swept."
  - "Effect of the longer span: settle what reads the usage record's Started or the session history span (the launch estimate median, the report day, timing and convergence figures) and whether each stays correct when a session is resumed long after it ended, including one that had already ended done and was added to history once."
  - "Webster tracking: internal/webstercli/wiring.go now calls TrackSessionUsage. Settle whether webster's launches carry the recipe, profile, row and role the history and the launch estimate are keyed by, so that they actually record history entries and get an expected time, and whether checkEndedSessionIsRecorded in wiring_test.go checks the estimate half of that change."
  - "Price table: check the Opus 5.6, Sonnet 5.6 and Sonnet 5.5 rows and the source comment above the prices table in pricing.go against the record's table, and whether another per-model table or alias mapping in the repository lacks the 5.6 models."
---

Seeded from the decision record and the committed diff of the four commits.
These are places to look, not findings.
