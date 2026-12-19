```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fixer carried out as proposed (F1, F3, F4, F5), using the fix-proposal lens.

**Finding 1 — MEDIUM — F4's start-time evidence in D3 and criterion 5**

The changed text is in D3 and in criterion 5. D3 reads "and that row's `latest.measured` equals the call's start time, named beside the figure". Criterion 5 reads "with the row's `latest.measured` equal to that call's start time".

Summary: the evidence names a time no gate output gives, so the equality cannot be shown as written. The value that does match is the tier0 run's start in the report's `tier_runs`.

Evidence:
- `latest.measured` is set from `record.Start`, the tier run record's own start (internal/gatecli/report.go:328-331).
- The record keeps the slot wait apart as `WaitStart` (internal/gateslot/runlog.go:88-89). A call's start therefore comes before the tier's `Start` by the build and the slot wait.
- The value that `measured` does equal is the `start` field of that call's tier0 row in `lym gate report`'s `tier_runs`. It is formatted from `record.Start` (report.go:429, :440), in RFC3339 with whole seconds.
- The rule should be: match `latest.measured` to the `tier_runs` row of that call (its `call_id`) at seconds precision. As written, "the call's start time" is a different time, and an exact equality will not hold.

**Finding 2 — MEDIUM — F3's addition to D3 and criterion 5**

The changed text in D3 reads "its hand-written gate and fabric config text ... are stand-ins ... no new test uses them". Criterion 5 extends the same no-new-use rule to "the CLI's stand-ins D3 names".

Summary: the new ban contradicts D6, which still folds the `verify` verb test onto the rig and asks for `fabricSync` flows. Both need hand-written tier and fabric config, and no writer exists for either.

Evidence:
- D6 asks for "the `verify` verb against real shell processes, folded from its own scratch repository onto the rig". That folded flow is a new test.
- Today that test configures its tiers' shell commands only through the marshalled map in `verifyGateConfig` (internal/webstercli/verify_integration_test.go:43-49) or through a string edit of the template (`seedHubGateConfig`, refusedverb_helper_test.go:54).
- `gateslot.ConfigTemplate()` ships `tiers: {}`, and gateslot has no writer that sets tiers.
- The replacement webster-shed.md names for these rows ("Each config's own template and writer") cannot give a tier command.
- So D6's verify flow cannot be built without the stand-in that D3 now bars from new tests.
- D3 needs one of two changes: carve the gate config text out for D6's verify flow, or keep that test as a standing fake instead of folding it.

The proposals behind F1 and F5 gave me no breaking case.

Tool calls:
1. Grep of gatecli run-record start fields, `runplan.WriteReport`, a gateslot config writer and `CheckParent`. My context lacked where a run record's start is set and whether writers exist for the banned texts.
2. Grep for where `record.Start` is assigned and for any start time the call prints. My context lacked what start time a gate call shows.
3. Read of report.go:418-440 and gateslot runlog's `WaitStart`. My context lacked how the report's `tier_runs` start maps to `record.Start`.
4. Grep for a gate config writer and the two webstercli gate-config helpers. My context lacked whether a writer can set tier commands.

I created no throwaway repositories.
