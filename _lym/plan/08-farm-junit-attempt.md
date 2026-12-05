# Card 8 — farm-junit-attempt

**Create:**
- `plan:internal/gatecli#farmResultsFile` -> `type farmResultsFile struct`
- `plan:internal/gatecli#farmResultsFile.ReceiveResults` -> `func (f *farmResultsFile) ReceiveResults(chunk farmwire.ResultsChunk) error`
- `plan:internal/gatecli#farmResultsOutput` -> `type farmResultsOutput struct`
- `plan:internal/gatecli#TestFarmResultsFile` -> `func TestFarmResultsFile(t *testing.T)`

**Edit:**
- `internal/gatecli#renderTierCommand` -> `func renderTierCommand(number int, tier gateslot.Tier, targets, testTargets, terms []string, gateWord string, args []string) (string, error)`
- `internal/gatecli#runCommandStep`
- `internal/gatecli#farmRunRequest`
- `internal/gatecli#runFarmAttempt`
- `internal/gatecli#farmBar`
- `internal/gatecli#TestRenderTierCommand`
- `internal/gatecli#TestFarmRunRequest`
- `internal/gatecli#TestFarmBar`
- `internal/gatecli#runAttemptRows`
- `internal/gatecli/farmdoc.go`

**Extends:**
- `internal/gatecli/doc.go`
- `docs/gate-farm.md`

**Uses:**
- `internal/farmwire#JUnitFileEnv`
- `internal/farmwire#ResultsChunk`
- `internal/farmwire#MaxResultsFileBytes`
- `internal/gateslot#FarmResultsReceiver`
- `internal/gateslot#ResultsJUnit`
- `internal/gatecli#pytestCounter.readInvocation`
- `internal/gatecli#noVerdictResult`
- `internal/gatecli/testdata/junit/passed.xml`

**Intent:** Run a `results: junit` tier on the farm and count it from the file the farm sends back, as a local run's (D3).

`renderTierCommand` gains `gateWord`, shell text the gate puts verbatim at the front of `{args}`, outside the quoting the call's own words get;
"" puts nothing.
`runCommandStep` and `TestRenderTierCommand` pass "", so the local line is unchanged;
`TestRenderTierCommand` gains a row whose gate word stands unquoted ahead of the quoted args.
`farmRunRequest` passes `--junit-xml="$LYM_JUNIT_FILE"`, the name from `farmwire.JUnitFileEnv`,
for a `results: junit` tier and "" otherwise, and sets the request's `JUnitResults`;
the farm's shell expands the variable, which the farm sets (card 6).
Only the tier's command takes the word, never the build's line.

`runFarmAttempt`, for a `results: junit` tier, passes `lease.Run` a `farmResultsOutput` as output:
the counter for the run's output, and a `farmResultsFile` as its `gateslot.FarmResultsReceiver`.
`farmResultsFile.ReceiveResults` writes each chunk at its offset into the file:
`run.junitFile` when the caller set one, else `gate.xml` in a fresh `lymtemp.MkdirTemp("gate-pytest-")` directory, removed after counting.
A chunk whose offset is not the bytes written so far, or that passes `farmwire.MaxResultsFileBytes`, marks the file incomplete,
and it and every later chunk are dropped;
`ReceiveResults` returns nil for them, so the run still finishes with its result.
It returns an error only when writing the file fails, which ends the run as an output error does.
Once the run finished with a result, an incomplete file, one never ended by a `Last` chunk, has no verdict:
`noVerdictResult` with the cause `the farm sent back no JUnit XML file of at most 32 MiB`, the size derived from the constant,
so the tier runs again on this machine as any no-verdict attempt does.
A complete file goes to the pytest counter's `readInvocation` with the farm's exit code,
and the judged code it returns is the `exit` `finishTierRun` gets,
so exit 5 reads as a pass there and in `farmRerunCause`, as it does locally.

`farmBar` keeps a `results: junit` tier with more than one invocation on this machine,
as it does a vstest tier, since one file would hold every invocation's runs;
its doc comment, and `farmdoc.go`'s list of the tiers that may go to the farm, name the pytest counter with that bound.
A vstest tier with a results file stays local, unchanged.

`doc.go`'s pytest paragraph gains that on the farm the file comes back in results chunks,
and a farm attempt whose file is missing or over 32 MiB has no verdict and the tier runs again on this machine.
`docs/gate-farm.md`'s line on the vstest tiers that stay on the hub's machine gains a `results: junit` tier with more than one invocation.

`TestFarmResultsFile` is tier0: chunks in order join into the file; an empty last chunk ends an empty file;
a gap, a chunk past the cap and chunks with no last one each leave it incomplete,
and `ReceiveResults` returns nil for the gap and the over-cap chunk.
It adds about 0.1 seconds to one `tier0` run.
`TestFarmRunRequest` gains a row: a junit tier with a build sends a command line holding `--junit-xml="$LYM_JUNIT_FILE"` ahead of its quoted args,
a build line without it, and `JUnitResults` set.
`TestFarmBar` gains a row: a junit tier with two invocations stays local, naming why.
The rows add under 0.05 seconds to one `tier0` run.
`runAttemptRows` (tier1, on a live farm) gains two rows:
a pytest tier whose command copies `passed.xml` to `"$LYM_JUNIT_FILE"` passes with the recording's counts, as a local run would;
one whose command writes no file has no verdict naming the missing file.

**ImpactSummary:** `renderTierCommand` gains one parameter at its three call sites; farm attempts of other tiers and every local run are unchanged.
