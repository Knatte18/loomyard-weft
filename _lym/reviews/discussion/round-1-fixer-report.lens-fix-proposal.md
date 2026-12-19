```yaml
lens: fix-proposal
outcome: reported
```

I checked the proposals the fixer carried out as written (F1, F2, F3, F4, F5, F7, F8). The F5 and F2 proposals each fail on a concrete case, and the F2 change also contradicts itself on the shared release.

- **MEDIUM — D7, as F5 proposed: "a `latest` entry whose `measured` time falls after the measuring call's start".** The check rejects a call that did run the package.
  - `internal/gatecli/report.go:331` sets `latest[key] = latestCost{…, Measured: record.Start}`.
  - `report.go:342` sets the call's start to `record.Start`, and `:345` lowers it to the earliest record's start.
  - So `measured` is never after the call start; it is equal or later. For a call with one `tier1` record, or for the package measured in the call's first record, `measured` equals the call start exactly, and the check as written fails.
  - The same wording is in the `Review: D7` criterion ("falling after the call's start").
  - Fix: "at or after the call's start", or "equal to the start of one of that call's tier records".

- **MEDIUM — D5 Kept bullet, as F2 proposed: the root refusal "keeps a test or row through the real mode".** The plan cannot carry out this step.
  - The root refusal is held by `lymnet/farmserve/probe_test.go:37` (`RootIsRefused`), a `tier0` row that fakes `EffectiveUID: func() int { return 0 }`.
  - A real start probe refuses root only when the test process runs as root, which no gate does.
  - Fix: drop "through the real mode" for the root refusal and name `TestProbeMachine`'s row, which already holds it. Keep the real-mode demand for the namespace tests' mask and no-capability start.

- **MEDIUM — D4 farmserve `tier1` paragraph, the F2 change.** The paragraph contradicts itself on the shared release.
  - It keeps "the decision cases they hold today become rows of D2's tables".
  - It now also says `TestAFarmUserServerTakesOnlyAVerifiedNewerSharedRelease` "keeps a case per check … the pin, a newer serial, no refusal and the plugin's tree hash" through the real mode.
  - Those four are the decision cases of D2's family "the shared release's take or refuse choice, verified and newer". A coder cannot tell whether they move to rows or stay real, and doing both covers one behaviour twice.
  - Under D5's delete rule ("A narrow test whose rule a row of D2 … covers"), the real cases are deletable once the rows exist, yet D4 keeps them.
  - Fix: take the review's other option (D8 rewrites `PATTERN-lym-release`'s clause to name the D2 table). Or drop "the shared release's take or refuse choice" from D2's farmserve list, so the real test keeps those cases alone.

No throwaway repositories were created.

Tool calls:
- Read `internal/gatecli/report.go:296-345` and grepped `lymnet/farmserve/probe_test.go` for root/euid: my context had only the grep hits for `latestCost` and `callCounts`, and no test body for the root refusal.
