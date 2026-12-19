# Card 9 — boardcli-run-settings-rule

**Create:**
- `plan:internal/boardcli#callerFacts` -> `type callerFacts struct`
- `plan:internal/boardcli#callerRead` -> `type callerRead int`
- `plan:internal/boardcli#judgeRunSettingsCaller` -> `func judgeRunSettingsCaller(facts callerFacts) (callerRead, error)`
- `plan:internal/boardcli#TestJudgeRunSettingsCaller` -> `func TestJudgeRunSettingsCaller(t *testing.T)`

**Edit:**
- `internal/boardcli#refuseRunSettingsCaller`

**Delete:**
- `internal/boardcli#refuseSandboxProfile`
- `internal/boardcli#refuseBeamOrchOutsideBeam`

**Uses:**
- `internal/boardcli#autonomyBlock`
- `internal/boardcli/doc.go`

**After:**
- `1-boardengine-hold-judgement`

**Intent:** Move the run-settings caller refusals of `internal/boardcli/runsettings.go` into the pure `judgeRunSettingsCaller`, per D1 to D3.
It decides over the strand name and the facts the board reads, and its `callerRead` result names the read due next, so the code reads no more than the rule needs and in the same order as before (D2).

- `callerFacts` holds the strand name, the project links in order (the payload's, then the stored one when it differs on an existing entry), the beams `BeamUnder` returned for the links read so far,
  the profile-alone change (`*profileWrite`, nil when another value changes), whether the sandbox check ran with its answer and error, and whether the parent beam was read with its slug.
- `callerRead` takes the values none, the beam of the next link, the sandbox check and the parent beam; none with a nil error passes, none with an error refuses.
- The rule, unchanged: a strand name that does not parse or carries no slug passes; a triage strand passes; a non-orch role is refused, unless the profile alone changes,
  when a session whose hub owns this hub as a sandbox may set a profile that sets no `beam.autonomy`;
  an orch passes when every link's beam is its own slug, and otherwise is refused naming the beam's parent orch.
- `refuseRunSettingsCaller` keeps its signature and becomes the read loop: it calls the judge, makes the read it names on `b` (`BeamUnder`, `SandboxOwnerRun` or `ParentBeamOf`), records the fact and calls it again.
  A `BeamUnder` or `ParentBeamOf` error is returned as it is, as today.
- `refuseSandboxProfile` and `refuseBeamOrchOutsideBeam` are deleted; their only caller is `refuseRunSettingsCaller`, and their words move into the judge unchanged.

`TestJudgeRunSettingsCaller` is a tier0 table test in the new internal test file `internal/boardcli/runsettingsrule_test.go`, every row with literal facts and, for a refusal, the whole error text with its way forward as a literal.
Rows: no slug, triage, a task session refused, a task session's profile alone on a sandbox hub, the same with an autonomy-setting profile refused, a sandbox check that fails, a sandbox check that says no,
an orch within its beam, an orch with a link outside its beam refused naming the parent orch, an orch whose stored project leaves the beam, and each `callerRead` step asked for in order.
It adds about 0.1 seconds to one tier0 run.
It holds the refusal family `TestCLI`'s steps `stepRunSettings`, `stepAccount` and `stepProjectRunSettings` prove through the CLI; card 12 cuts those steps to one refusal per family.

**ImpactSummary:** One unexported caller check in `runsettings.go` is rebuilt over a pure judge; its single caller `prepareEntrySettings` and every refusal's words stay as they are, and two unexported helpers with no other caller go.
