# Card 11 — engine-rig

**Create:**
- `internal/websterengine/broadrig_test.go`
- `plan:internal/websterengine_test#webRigTemplate` -> `var webRigTemplate *hubforge.Registration`
- `plan:internal/websterengine_test#webRig` -> `type webRig struct`
- `plan:internal/websterengine_test#newWebRig` -> `func newWebRig(t *testing.T) *webRig`
- `plan:internal/websterengine_test#webRig.commit` -> `func (r *webRig) commit(t *testing.T, path, content, subject string) string`
- `plan:internal/websterengine_test#webRig.seedRun` -> `func (r *webRig) seedRun(t *testing.T, plan plankit.Plan) *websterengine.State`
- `plan:internal/websterengine_test#webRig.setGateCommand` -> `func (r *webRig) setGateCommand(t *testing.T, command string)`
- `plan:internal/websterengine_test#webRig.head` -> `func (r *webRig) head(t *testing.T) string`
- `plan:internal/websterengine_test#webRig.writeOutcome` -> `func (r *webRig) writeOutcome(t *testing.T, outcome string)`

**Uses:**
- `internal/hubforge#CopyRegistered`
- `internal/hubforge#Registration`
- `internal/hubforge#AddPair`
- `internal/gitkit#CommitFile`
- `internal/configengine#Set`
- `internal/testkit/plankit#Write`
- `internal/websterengine#SaveState`
- `internal/websterengine#RestampPlanBaseline`
- `internal/websterengine#Geometry`
- `internal/websterengine#OutcomePath`
- `internal/testkit/lymbin#PutFirstOnPath`
- `internal/fabricengine/broadrig_test.go`

**Intent:**
Add the engine's one shared rig (D4), `internal/websterengine/broadrig_test.go`, an untagged support file of the external test package `websterengine_test`,
since `internal/hubforge` imports `websterengine` and an internal test cannot import it.
It follows `internal/fabricengine/broadrig_test.go`.

- `webRigTemplate` is a `hubforge.Registration` declared once, a hub at the `.` anchor holding one pair, so each copy is one template copy and no pair is added per test.
- `newWebRig` copies the template with `hubforge.CopyRegistered` and fills `webRig`: the hub, the pair's code worktree,
  and the `websterengine.Geometry` over it with the run, reports, plan and scratch directories the production wiring names, its `Git` left nil so the real repository is read.
- `commit` writes a file and commits it with `gitkit.CommitFile`, returning the commit.
- `seedRun` writes the plan with `plankit.Write`, saves the run's state through `websterengine.SaveState` and its plan baseline through `websterengine.RestampPlanBaseline`, the real writers, and returns the state.
- `setGateCommand` writes the worktree's `gate.yaml` through `configengine.Set` over `gateslot`'s own template and edits no byte of the file (the arbiter's configengine.Set decision).
  It sets the tier whole as one key-value pair, `tiers.<tier>` to a flow mapping of `command`, `timeout_min` and `counter`, the shape `internal/gateslot/template.yaml`'s comment documents for `lym config gate --set`.
  It also puts the built `lym` first on `PATH` through `lymbin.PutFirstOnPath`, since the gate's command is a `lym gate test` call;
  `PATH` is process-global, so a test that calls it runs without `t.Parallel` and says so, as `verifygate_integration_test.go`'s repository does today.
- `head` returns the worktree's HEAD.
- `writeOutcome` writes `outcome.yaml` naming the outcome at `websterengine.OutcomePath` of the rig's run directory.
  The file is an agent's output whose one parser is `websterengine`'s own `parseOutcome`, so the engine's own tests write it as their module's format (`PATTERN-test-stand-ins`);
  D3's bar on hand-written `outcome.yaml` text names the CLI's stand-ins, never the parser's own package.
- The rig also holds the assertion helpers the flows share, each a member of `webRig` the flow cards use.

No test uses the rig yet, so no gate time changes.
It adds no stand-in: git, the hub and every record are real (D3).

**Commit:** 11: Add the webster engine's shared broad-test rig
