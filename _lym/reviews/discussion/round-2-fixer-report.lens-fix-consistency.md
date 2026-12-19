```yaml
lens: fix-consistency
outcome: reported
```

Lens: fix-consistency. I checked the change set against the decisions, criteria and support-log entries it touches.

**1. MEDIUM — D3's new CLI stand-in list conflicts with D6's `verify` flow, which D3 leaves untouched**
- **Changed text:** D3 now has the CLI's "hand-written gate and fabric config text" among the stand-ins no new test uses, and so does the fifth acceptance criterion.
- **Conflict:** D6 still folds the `verify` verb test onto the rig as a new tier1 flow "against real shell processes". That test gets its gate config, which names a shell command and a final tier, only from the hand-written text in `verifyGateConfig` (`internal/webstercli/verify_integration_test.go:41-43`, used at :90 and :247).
- **Why no replacement exists:** `gateslot` has only `ConfigTemplate()` (`internal/gateslot/configtemplate.go:13`). It has no writer that takes a command or a tier.
- **Same pattern elsewhere:** D6's wiring flow uses `seedHubGateConfig` (`refusedverb_helper_test.go:48`, `wiring_test.go:819`).
- **Result:** the new rule and the existing D6 flows contradict each other, and neither D3 nor D6 says how a rig flow gets a gate config with a chosen command.

**2. LOW — D3 now names `shuttlefake.Reed` and `shuttlefake.Engine` as stand-ins no new test uses, but D5's run-level bullet still prescribes a new flow over them**
- **Conflict:** D5 drives the run "through `realMasterStarter` … over a real `shuttleengine.Runner`". That runner is built over these fakes (`runlevel_test.go:328-329`).
- **Who settles it:** this is the premise of review F2, which is held by the parent. Whatever the parent rules on F2 has to update D5's bullet and the D5 acceptance criterion so they agree with the new D3 sentence.

The rest of the change set agrees with what it touches:
- the D10, Scope, criterion, open-risk and auto-mode edits;
- support-log Q5 and the Round 2 entry;
- D6's "D7's last-but-one sentence" (D7's fourth of five sentences, the not-deleted-until rule);
- D4's rule wording;
- D9's `--no-carry` and its criterion.

I created no throwaway repositories.

Tool calls:
- One grep, of the gate-config helpers in `internal/webstercli` tests and the writer functions in `internal/gateslot`. My context held D6's `verify` flow but not how its test gets a gate config, or whether a writer exists to replace that.
