# Card 20 — cli-verify-flow

**Edit:**
- `internal/webstercli#TestVerifyVerb`
- `internal/webstercli#TestGateParity_VerifyGate`

**Delete:**
- `internal/webstercli#newVerifyFixture`
- `internal/webstercli#verifyGateConfig`

**Uses:**
- `plan:internal/webstercli#newCLIRig`
- `plan:internal/webstercli#cliRig.run`
- `plan:internal/webstercli#cliRig.commit`
- `plan:internal/webstercli#cliRig.setConfig`
- `internal/webstercli#gateVerdict`
- `internal/webstercli#verbVerdict`

**After:**
- `16-cli-rig`

**Intent:**
Fold the `verify` verb's tests from their own scratch repository onto the rig (D6), keeping both tests and every expected value.

- `TestVerifyVerb` in `verify_integration_test.go` stays tier1 and becomes the verify verb's flow: its subtests run `lym webster verify` against real shell processes over one rig hub,
  the gate's tier command written through `setConfig` for each case, and assert the verdicts and keys they assert today.
- `TestGateParity_VerifyGate` in `verify_parity_integration_test.go`, the verify-parity test D6 keeps, stays tier1 and runs over the same rig, holding the three verify gates to one verdict with its expected values unchanged.
- `newVerifyFixture` and `verifyGateConfig`, whose hand-written gate config text the arbiter's configengine.Set decision bars from a new test, are deleted with no caller left.
- Each case's gate is a tier set whole through `setConfig` as `tiers.<tier>` to a flow mapping of `command`, `timeout_min` and `counter`,
  the shape `internal/gateslot/template.yaml`'s comment documents for `lym config gate --set`, so `configengine.Set` writes every value the cases need.
  The arbiter's fallback, a case left on a fixture of its own when `configengine.Set` cannot set its value, is named in the change description should a case still need it.
- Both tests put the built `lym` first on the process-global `PATH`, as their fixture does today, so they run without `t.Parallel`, a comment naming `PATH`.

**ImpactSummary:** Test-only: two tier1 tests of `webstercli` move onto the rig with their assertions unchanged, and their two fixture helpers go with no other caller.

**Commit:** 20: Fold the verify verb's tests onto the CLI rig
