# Card 3 — results-file-seam

**Create:**
- `plan:internal/gatecli#invocationResults` -> `type invocationResults struct`
- `plan:internal/gatecli#startInvocationResults` -> `func startInvocationResults(run tierRun, counter counter) (invocationResults, []string)`
- `plan:internal/gatecli#invocationResults.finish` -> `func (r invocationResults) finish(counter counter, exit int) int`
- `plan:internal/gatecli#invocationResults.discard` -> `func (r invocationResults) discard()`

**Edit:**
- `internal/gatecli#runCommandStep`
- `internal/gatecli#runInvocations`
- `cmd/lym#fileLengthRatchet`

**Delete:**
- `internal/gatecli#removeResultsDir`

**Uses:**
- `internal/gatecli#vstestResultsArgs`
- `internal/gatecli#readTRXResults`
- `internal/gatecli#vstestCounter`

**Intent:** Move the per-invocation results-file handling out of `tierrun.go` into a new file, a pure refactor.
`tierrun.go` is on the file-length ratchet at 1138 lines and may only shrink (PATTERN-file-length),
and card 4 adds the JUnit file beside the TRX directory in the same place.

`startInvocationResults` takes what `runCommandStep` does before rendering:
it opens a vstest counter's invocation (`startInvocation`, for every vstest tier, with or without a results file),
and for a `results: trx` tier makes the temp directory and returns `run.args` opened with `vstestResultsArgs`.
It returns `run.args` unchanged otherwise, and logs and keeps the console counts when the directory cannot be made, as today.
`finish` takes what runs after the command: flush the counter, read the TRX files into the vstest counter, remove the directory.
It returns the exit code the tier is judged by, which for a TRX tier is the code it was given;
card 4 makes it judge a pytest invocation's.
`discard` removes the directory of an invocation whose command could not be rendered.
`removeResultsDir` folds into the new file and is deleted; `runCommandStep` is its only caller.
`runCommandStep` calls the three in place of its inline code, and assigns `finish`'s result to `exit`.
The sentences of `runInvocations`' doc comment that describe the TRX directory move to `startInvocationResults`' doc.

`tierrun.go` shrinks, and `cmd/lym/filelength_test.go`'s `fileLengthRatchet` entry for it is lowered to its new line count.
`TestRunTierReadsTheVSTestResultsFile` (tier1) covers the moved behaviour unchanged; the card adds no test.

**ImpactSummary:** Internal to `gatecli`'s tier run: one caller of the moved code, its behaviour unchanged, and one ratchet entry lowered.
