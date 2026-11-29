```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1 change (commit 769b10492 plus the `summary.md` edit).

**MEDIUM: the removed row left no test of an unattended accept passing a Bouncer round, and `summary.md` still says there is one**

- **Changed text:** `internal/loomcli/circling_test.go`, the row removed from `TestCirclingVerb_Records` ("unattended accept of a decision escalation whose open BLOCKING findings are all decision-class").
- **Stale sibling:** the `## Tests` section of `_lym/landing/summary.md` still reads "`loomcli`: unattended accept refusals and passes at Bouncer rows and Finalize."
- **Evidence:**
  - The removed row was the only unattended `accept` at a Bouncer row that expected exit 0.
  - The remaining `TestCirclingVerb_Records` rows that use autonomy are "accept at level true over open BLOCKING findings" and "unattended continue over open BLOCKING findings".
  - The only unattended pass in `TestCirclingVerb_AcceptsFinalizeFixReviewHalt` is on the Finalize path, which never calls `unattendedAcceptHold`.
  - `circling_integration_test.go:163` expects a refusal.
  - So an `unattendedAcceptHold` that held every round would pass these tests.
- **Possible change:** add a `TestCirclingVerb_Records` row for an unattended accept over facts with no open BLOCKING entry, a green live gate and every input read. The decision cause fits. This restores the pass coverage and keeps the summary sentence true.

I found no other disagreement. My searches of the contracts, docs and stencils turned up no other text stating the class-decision exemption, and the arbiter stencil's unattended rule now matches the verb.

Tool calls (3 of 6):
- Searched code, contracts and docs for prose on unattended or decision accepts: my context held only the narrower greps.
- Read `bouncerdecision.go` routing and brief text: my context had not shown that file.
- Searched `internal/loomcli/*_test.go` for unattended cases: my context lacked the integration tests.
