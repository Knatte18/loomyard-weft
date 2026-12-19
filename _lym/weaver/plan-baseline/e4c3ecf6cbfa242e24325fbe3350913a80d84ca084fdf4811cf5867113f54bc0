# Card 16 — cli-rig

**Create:**
- `internal/webstercli/broadrig_test.go`
- `plan:internal/webstercli#cliRigTemplate` -> `var cliRigTemplate *hubforge.Registration`
- `plan:internal/webstercli#cliRig` -> `type cliRig struct`
- `plan:internal/webstercli#newCLIRig` -> `func newCLIRig(t *testing.T) *cliRig`
- `plan:internal/webstercli#cliRigSubpathTemplate` -> `var cliRigSubpathTemplate *hubforge.Registration`
- `plan:internal/webstercli#newCLIRigAtSubpath` -> `func newCLIRigAtSubpath(t *testing.T) *cliRig`
- `plan:internal/webstercli#cliRig.run` -> `func (r *cliRig) run(t *testing.T, args ...string) map[string]any`
- `plan:internal/webstercli#cliRig.commit` -> `func (r *cliRig) commit(t *testing.T, path, content, subject string) string`
- `plan:internal/webstercli#cliRig.seedRun` -> `func (r *cliRig) seedRun(t *testing.T, plan plankit.Plan) *websterengine.State`
- `plan:internal/webstercli#cliRig.setConfig` -> `func (r *cliRig) setConfig(t *testing.T, module, key, value string)`
- `plan:internal/webstercli#cliRig.failCorrespondenceRecord` -> `func (r *cliRig) failCorrespondenceRecord(t *testing.T)`

**Uses:**
- `internal/webstercli/doc.go`
- `internal/hubforge#CopyRegistered`
- `internal/hubforge#Registration`
- `internal/gitkit#CommitFile`
- `internal/configengine#Set`
- `internal/testkit/plankit#Write`
- `internal/websterengine#SaveState`
- `internal/websterengine#RestampPlanBaseline`
- `internal/webstercli#websterCLI.wire`
- `internal/webstercli#websterCLI.addVerbs`
- `internal/clihelp#ExecuteIn`
- `internal/testkit/stencilkit#SeedInto`

**Intent:**
Add the CLI's one shared rig (D4), `internal/webstercli/broadrig_test.go`, an untagged support file of package `webstercli`;
`internal/hubforge` does not import `webstercli`, so the rig lives in the package with its tests.

- `cliRigTemplate` is a `hubforge.Registration` declared once, a hub at the `.` anchor holding one pair.
- `cliRigSubpathTemplate` is the same hub at the `backend` anchor, for the pre-run's subpath-anchored case.
- Each registration's `Build` seeds the shipped stencils into the hub with `stencilkit.SeedInto`, since the verbs read them from disk.
  It writes no config: a rig hub's `batcher.yaml` reads as its template.
- `newCLIRig` copies `cliRigTemplate` with `hubforge.CopyRegistered` and wires a `websterCLI` over the pair's location through `websterCLI.wire` in hub mode, as the verb's own pre-run does.
  `newCLIRigAtSubpath` does the same over `cliRigSubpathTemplate`.
- `run` builds the verbs through `websterCLI.addVerbs` under a root command, executes one `lym webster` verb with `clihelp.ExecuteIn` at the pair's anchor directory, and returns the decoded envelope.
- `commit` commits a file in the pair's code worktree with `gitkit.CommitFile`.
- `seedRun` writes the plan with `plankit.Write` and saves the run state and plan baseline through `websterengine.SaveState` and `websterengine.RestampPlanBaseline`.
- `setConfig` writes a hub config value, the gate tier command or a fabric key, through `configengine.Set` over its module's template and edits no byte of the file (the arbiter's configengine.Set decision);
  neither `verifyGateConfig`'s text nor `seedHubGateConfig`'s string replace is used.
  A gate tier is set whole as one pair, `tiers.<tier>` to a flow mapping of `command`, `timeout_min` and `counter`, the shape `internal/gateslot/template.yaml`'s comment documents for `lym config gate --set`.
- `failCorrespondenceRecord` removes fabric's correspondence index in the pair's records worktree and puts a directory at its path, as `reset_test.go`'s `squatCorrespondenceIndex` does,
  so the next records commit lands and recording it fails.
  It writes no byte of fabric's record: it provokes the real module's error through the state it reads (`PATTERN-test-stand-ins`).

No test uses the rig yet, so no gate time changes.
It adds no stand-in: no `shuttlefake` value, master starter, error closure or hand-written record (D3).

**Commit:** 16: Add the webster CLI's shared broad-test rig
