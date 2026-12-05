# The pytest counter reads JUnit XML results, here and from the farm

A gate tier may now set `counter: pytest` with `results: junit`, and the gate counts its run from the JUnit XML file pytest writes.
pytest's console output changes with plugins and verbosity, while its JUnit file is part of pytest itself.
The tier works on this machine and on the farm.

## What changes

- `internal/gateslot`: `counter: pytest` is a valid counter and `results: junit` a valid results value.
  They go together: `results: junit` needs the pytest counter and `{args}` in the command, and the pytest counter needs `results: junit`.
- `internal/gatecli`: the new `pytestCounter` and the JUnit reader in `junit.go` count passed, failed and skipped tests.
  A failed test is named by its node, `<classname>.<name>`.
  A collection error the file records counts as a failure, named by its node alone.
- The gate puts `--junit-xml=<file>` at the front of the tier's `{args}` words.
  A call whose own words hold `--junit-xml` or `--junitxml`, alone or with `=<value>`, is refused, as `trx.go` does for the vstest words.
- Exit code 5, pytest's "no tests were collected", is judged as exit code 0 with zero tests when the file holds no test.
  The gate's verdict, the green record, the halt code, the call's exit and the farm's rerun cause all read a pass.
- Any other non-zero exit fails the tier and names the exit code, with exit codes 2, 3 and 4 glossed.
  A missing or undecodable file fails the tier too and is named, whether pytest exited 0, 5 or another code.
- `tierRun.junitFile` lets a caller give the gate's `--junit-xml` its own file and keep it after counting.
  It is for a run of one invocation.
- Each invocation's results file is now made and read in `invocationresults.go`, shared with the vstest TRX handling that moved out of `runCommandStep`.

### On the farm

- A tier with `results: junit` sends a request with the new `JUnitResults` field.
- The hub renders the gate's word as `--junit-xml="$LYM_JUNIT_FILE"`, outside the quoting the call's own `{args}` words get, so the farm's shell expands it.
  The variable's name is the constant `farmwire.JUnitFileEnv`.
  Only the tier's `{args}` carries the word, never the build command.
- The farm sets the variable in the run's final env to a file in the run's temporary directory, outside the tree, so the stray-file check never sees it.
- A frame body is capped at `farmwire.MaxFrameBytes`, so the file cannot ride inside `farmwire.RunResult`.
  The farm sends it in the new `FrameResultsChunk` frames ahead of the run's end frame, each of at most `farmwire.MaxChunkBytes`.
  It sends the file only when it is at most `farmwire.MaxResultsFileBytes`, 32 MiB.
  A missing, non-regular or oversize file, or one reached through a link that leaves the run's directory, sends nothing and is logged on the farm.
- `internal/farmlisten` relays the chunks to the gate client in order with the run's output; a client that takes no chunks drops them.
- The hub writes the chunks into a file on this machine, and the counter reads it as it reads a local one.
  A farm attempt whose file is missing, out of order or over 32 MiB has no verdict, so the tier runs again on this machine.
- `farmBar` keeps a `results: junit` tier with more than one invocation on this machine, as it does a vstest tier, so one file never holds several runs.
- `farmwire.ProtocolVersion` goes from 9 to 10.

## Design decisions

- A tier whose `{targets}` or markers select no test passes vacuously, as a dotnet filter that matches no test does.
- A `--junitxml` in the project's `addopts` is overridden, since pytest reads the gate's option after `addopts`.
- A suite whose JUnit file passes 32 MiB runs on this machine after each farm attempt.
- A vstest tier with a results file stays on this machine, as it does today.

## To check by hand

- `internal/gatecli/testdata/junit/*.xml` were rebuilt from the output format of `_pytest/junitxml.py` in pytest 9.1.1 without a pytest run, as `sources.txt` says.
  They are not recordings of a real run.
  The tier1 contract test in `junit_integration_test.go` runs a real pytest over `testdata/pytestsuite` and compares it with them, and skips when `python3` or pytest is not on PATH.
  Run it on a machine that has both.
- A pytest invocation that writes no results file fails the tier rather than passing it.
  `readInvocation` in `pytestcounter.go` turns exit 0 and 5 into 1 for such an invocation, and `finish` in `invocationresults.go` calls it.
  No test pins the path of an invocation that never starts pytest, so check that every invocation reaches the counter.
- Farm servers must run the new protocol version 10 before a hub sends them a `results: junit` tier.

## Merge danger

**Door:** one-way
**Blast radius:** farm
