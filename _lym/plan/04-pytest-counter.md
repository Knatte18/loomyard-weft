# Card 4 — pytest-counter

**Create:**
- `plan:internal/gatecli#pytestCounter` -> `type pytestCounter struct`
- `plan:internal/gatecli#pytestCounter.readInvocation` -> `func (c *pytestCounter) readInvocation(path string, exit int) int`
- `plan:internal/gatecli#judgedPytestExit` -> `func judgedPytestExit(exit int, results junitResults) int`
- `plan:internal/gatecli#TestRunTierReadsTheJUnitFile` -> `func TestRunTierReadsTheJUnitFile(t *testing.T)`

**Edit:**
- `internal/gatecli#newCounter`
- `internal/gatecli#tierRun`
- `plan:internal/gatecli#startInvocationResults`
- `plan:internal/gatecli#invocationResults`
- `plan:internal/gatecli#invocationResults.finish`
- `internal/gatecli#resultsArgsRefusal`
- `internal/gatecli#conflictingResultsWord`
- `internal/gatecli#resultsFileLines`
- `internal/gatecli#TestResultsArgsRefusal`
- `internal/gatecli/doc.go`

**Uses:**
- `plan:internal/gateslot#CounterPytest`
- `plan:internal/gateslot#ResultsJUnit`
- `plan:internal/gatecli#readJUnitResults`
- `internal/gatecli#lineReader`
- `internal/gatecli/testdata/junit/passed.xml`
- `internal/gatecli/testdata/junit/failed.xml`
- `internal/gatecli/testdata/junit/collection-error.xml`
- `internal/gatecli/testdata/junit/no-tests.xml`

**Intent:** Count a `counter: pytest` tier run on this machine from the JUnit XML file the gate asks pytest for (D3).

`pytestCounter` implements `counter`: it passes every line through, as `vstestCounter` does, and parses none.
Its counts and failures come only from the JUnit files `readInvocation` reads, one per invocation, added up.
`TestsRun`, `Launches`, `PackageTimes`, `Unparsed`, `Unfinished` and `ToolSkips` return nil, as `vstestCounter`'s do.
`newCounter` returns it for `gateslot.CounterPytest`;
its error for any other kind names the three counters (`is not %q, %q or %q`).
No test asserts the old `is neither` text (`grep -rn "is neither" internal/gatecli` finds only the source).

`startInvocationResults` handles a `results: junit` tier:
the file is `run.junitFile` when the caller set one,
else `gate.xml` in a fresh `lymtemp.MkdirTemp("gate-pytest-")` directory,
and the returned args open with the one word `--junit-xml=<file>`, which `renderTierCommand` quotes with the call's own words.
`finish` flushes the counter, calls `readInvocation` and returns its exit, then removes the temp directory;
a file the caller named stays after counting.
`tierRun.junitFile` is that caller's way to give the gate's `--junit-xml` its own file and keep it,
which python-red-first uses in a later part;
with more than one invocation each one writes the same file, so the doc comment says a caller sets it for a run of one invocation.

`readInvocation` reads the file with `readJUnitResults` and adds its counts and failures.
The exit it returns is `judgedPytestExit`'s when the file was read:
exit code 5, pytest's "no tests were collected", reads as 0, and every other code stands.
A run whose `{targets}` or markers select no test therefore passes with zero tests,
and the gate's verdict, the green record, the halt code and the call's exit all read that pass,
since `finishTierRun` and everything after it read the judged code.
A file that is missing or unreadable keeps the run's code, or turns 0 and 5 into 1, so the tier fails.
`readInvocation` keeps a message for each, which `resultsFileLines` returns for a pytest counter as it does a vstest counter's run messages,
and `finishTierRun` prints, logs and counts among the causes on a failed run:
for a non-zero judged exit, `gate test: pytest of <tier> exited with code <N>`, naming code 2, 3 and 4 as an interrupt,
an internal error and a usage error;
for a file not read, `gate test: <tier> wrote no readable JUnit XML file at <path>: <cause>`.

`resultsArgsRefusal` also refuses, for a `results: junit` tier, a call word `--junit-xml` or `--junitxml`, alone or with `=<value>`,
with the same refusal text, since the gate owns the option;
the input that reaches it is a call whose words after `--` hold that option, after the tier passed `decodeTier`.
`conflictingResultsWord` takes the tier's results value, so a TRX tier refuses only its own words and a JUnit tier only its own.
New rows of `TestResultsArgsRefusal` cover both spellings for a junit tier, and a junit tier that lets a trx logger word pass.
The plan adds no test of its own for the refusal beyond those rows.

`TestRunTierReadsTheJUnitFile` is tier0 and lives beside `TestRunTierNoTestNotice` in `tierrun_test.go`,
whose `sh` tier commands it follows.
Its tier command copies a recording into the path the gate's word names and exits with a given code.
Rows:
`passed.xml` with exit 0 counts its tests and passes;
`failed.xml` with exit 1 fails naming the failed test and the exit code among the causes;
`collection-error.xml` with exit 2 counts the collection error as a failed test named by its node;
`no-tests.xml` with exit 5 passes, its record holding exit 0, outcome `passed` and no test, the record `recordPass` writes the green entry from;
no file with exit 0 fails, naming the missing file;
a run whose `junitFile` the test sets leaves that file in place.
It adds about 0.5 seconds to one `tier0` run.

`doc.go`'s Counters section names the `pytest` counter beside `go-json` and `vstest`,
and gains a passage after the TRX one: the gate's `--junit-xml` word, the refused call words, exit 5 judged as 0 and a missing file failing the tier.

**ImpactSummary:** Adds a third counter to `gatecli`'s tier run; the TRX path and its refusals keep their behaviour, and only `newCounter`'s error text changes wording.
