# Card 2 — junit-reader

**Create:**
- `plan:internal/gatecli#junitResults` -> `type junitResults struct`
- `plan:internal/gatecli#junitTestCase` -> `type junitTestCase struct`
- `plan:internal/gatecli#readJUnitResults` -> `func readJUnitResults(path string) (junitResults, error)`
- `plan:internal/gatecli#TestReadJUnitResults` -> `func TestReadJUnitResults(t *testing.T)`
- `plan:internal/gatecli#TestPytestJUnitContract` -> `func TestPytestJUnitContract(t *testing.T)`
- `internal/gatecli/junit_test.go`
- `internal/gatecli/junit_integration_test.go`
- `internal/gatecli/testdata/junit/passed.xml`
- `internal/gatecli/testdata/junit/failed.xml`
- `internal/gatecli/testdata/junit/collection-error.xml`
- `internal/gatecli/testdata/junit/no-tests.xml`
- `internal/gatecli/testdata/junit/sources.txt`
- `internal/gatecli/testdata/pytestsuite/test_passing.py`
- `internal/gatecli/testdata/pytestsuite/test_failing.py`
- `internal/gatecli/testdata/pytestsuite/test_broken.py`

**Uses:**
- `internal/gatecli#tierCounts`
- `internal/gatecli#runFailure`
- `internal/gatecli#nonEmptyLines`

**Intent:** Add the JUnit XML reader the pytest counter counts from, in a new file beside `trx.go`,
with recordings of a real pytest and the contract test that holds them to it.

`readJUnitResults` decodes the JUnit XML file at path with `encoding/xml`.
pytest writes a `<testsuites>` root holding `<testsuite>` elements, and older pytest a bare `<testsuite>` root; both are read.
Each `<testcase>` counts as discovered.
One holding `<failure>` or `<error>` counts as failed, one holding `<skipped>` as skipped, any other as passed.
A failed test's `runFailure` names the test by its node as the file gives it:
`<classname>.<name>`, or `<name>` alone when `classname` is empty, as pytest writes a collection error
(`<error message="collection failure">` on a test case named after the module, `_pytest/junitxml.py:210`).
Its lines are the element's `message` attribute and text, cut to `failureKeptLines` with the rest counted, as `trxResults.add` does.
`junitResults` holds the `tierCounts` and the failures; `junitTestCase` is the decoded `<testcase>`.
A file that cannot be read or decoded returns the error, which the counter names (card 4).

The recordings come from a real pytest run over the fixture suite under `testdata/pytestsuite`:
`test_passing.py` holds two passing tests and one `pytest.mark.skip` test;
`test_failing.py` holds one passing and one failing test, its assertion message spanning more than one line;
`test_broken.py` imports a module that does not exist, so its collection fails.
Each recording is one pytest command over a copy of that suite:
`passed.xml` from `test_passing.py` (exit 0);
`failed.xml` from `test_failing.py` (exit 1);
`collection-error.xml` from `test_broken.py` (exit 2, an interrupt with one collection error);
`no-tests.xml` from `test_passing.py -k nothing_matches` (exit 5, no test collected).
`sources.txt` names, per recording, its command, the exit code it gave, the date and the pytest version,
the recording's source beside it as PATTERN-test-stand-ins asks.

`junit_test.go` is tier0.
`TestReadJUnitResults` runs `readJUnitResults` over every recording, a table row each,
and compares the counts and the failed tests' names and first lines with literals taken from the recording.
It also has a row for a file that is no XML, which returns an error.
It adds about 0.1 seconds to one `tier0` run.

`junit_integration_test.go` is tier1.
`TestPytestJUnitContract` is the contract test: it skips with `python3 is not on PATH` when `python3` is missing,
and with a line naming pytest when `python3 -m pytest --version` fails.
It copies `testdata/pytestsuite` into a temp directory, so pytest leaves no cache or bytecode in the tree,
and runs each recording's command there with `-p no:cacheprovider` and `PYTHONDONTWRITEBYTECODE=1`,
writing the file to `--junit-xml=<temp path>`.
It compares the exit code with the one `sources.txt` names,
and the counts and failed tests' names `readJUnitResults` reads from the fresh file with those it reads from the recording, never free text.
With its `-record-junit` test flag (declared with `flag.Bool` in the test file)
it writes each fresh file over its recording and rewrites `sources.txt` instead of comparing.

The implementer records through that flag:
`lym gate test --wait --tier 1 ./internal/gatecli -- -run TestPytestJUnitContract -record-junit`.
The gate's own run of pytest is not an agent shell command, so `shuttle.deny_python` does not refuse it.
When this machine's gate cannot run pytest, the implementer asks its parent whether pytest can be made available.
Failing that it writes the recordings from pytest's `_pytest/junitxml.py` output format,
and marks each as rebuilt in `sources.txt`, naming that source;
`TestPytestJUnitContract` is what replaces them.

**ImpactSummary:** New reader file, recordings and tests only; no existing member changes.
