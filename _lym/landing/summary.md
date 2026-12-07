# Declared counter kinds with vitest, and per-kind farm dependency dirs

## What changes

**Counter kinds are declared in `internal/langtable`.**
`go-json`, `vstest`, `pytest` and `vitest` are a closed set of `CounterKind`s.
Each kind's `Declaration()` states:
- the results format its tier reads (none, `trx` or `junit`) and whether that format is optional;
- whether it may keep a test cache;
- the three facts farm placement needs: counts per invocation, a results file that keeps the tier local, and one invocation per results file.

`internal/gateslot` validates a tier's `counter`, `results` and `test_cache` from the declaration (`checkTierCounter`).
This replaces the name switch and the pairing checks.
Existing `counter` and `results` values keep their names and meaning.
Only the refusal texts change, now naming the full kind list.

**One registry in `internal/gatecli`.**
`counterKinds` is keyed by kind. Each entry:
- builds the counter;
- writes the words that ask the runner for its results file, plus the words a narrowed share adds;
- names the words a call may not give;
- reads a finished invocation's results and exit code.

`newCounter`, `resultsArgsRefusal`, `startInvocationResults`, the run-message lines and the empty-invocation notice all go through the entry.
The `*pytestCounter` and `*vstestCounter` assertions and the `counterVSTest` comparisons outside the entries are gone.
pytest and vitest share one `junitCounter`, parametrised by the runner's name, its no-tests exit code and its exit meanings.
`gateslot.ResultsTRX`, `ResultsJUnit` and `CounterPytest` are removed.
Callers read `Tier.CounterKind()` and `Tier.ResultsFormat()` instead.

**The vitest counter.**
A `vitest` tier sets `results: junit`.
The gate opens its `{args}` with `--reporter=default --reporter=junit --outputFile.junit=<file>`.
A call's own `--outputFile`, alone, joined or with a reporter's name after a dot, is refused.
An invocation of a narrowed share of a computed, base or card scope also gets `--passWithNoTests`.
To mark those, `invocation` gains a `share` flag.
A whole or explicit-target invocation never gets it.
Counts and failures come from the JUnit file through the existing `junit.go` reader.
Every non-zero exit fails the run, and a missing or unreadable file fails it as an unread run.

**Farm wire and placement.**
`farmwire.RunRequest.JUnitResults` becomes `ResultsFormat` (`results_format`), naming the format.
`AsksForJUnitFile` reads it on the farm side.
`ProtocolVersion` goes from 11 to 12.
`farmcore.RunFacts` replaces `VSTest` and `JUnitResults` with the three declared facts, which `farmroute.go` sets from the declaration.
`RunBar` names no counter.
A farm run of a JUnit tier gets its kind's results words with the file as `"$LYM_JUNIT_FILE"`, and a share gets the share words too.

**Farm dependency directories belong to the dependency kind.**
`internal/lymdirs` names two roots: `FarmDependencyRootName` (`deps`, under the RAM root) and `FarmFetchRootName` (`fetched`, under the hub's farm directory).
A kind keeps its files in a directory named after itself, so uv-lock's wheel root moves to `deps/uv-lock` on the farm and `fetched/uv-lock` on the hub.
`FarmPythonWheelsDirName` and `FarmFetchedWheelsDirName` are gone.
uv-lock's server `settings` now set `UV_FIND_LINKS`, so the python row's `run_settings` no longer spell the path.
The neutral names:
- `DependencySource.Cache` becomes `FetchRoot`;
- the gate's `farmWheelDir` becomes `farmFetchRoot`;
- the trim item `itemHeldWheels` becomes `itemHeldParts`, with `ownSharedParts` in `trim.go`.

The farm's start-up sweep removes the old `pythonwheels` directory, since no kind names it any more.
`sharedDirNames` now keeps the top directory of a nested cache name, and `linkSharedCaches` creates a link's parent first.
Before it fetches, the hub removes its old fetch root (`wheels` in the farm directory, `FarmRetiredFetchRootName`).
A hub's wheels under the old name are fetched again once.

**Docs.**
gatecli's Counters section moves from `doc.go` into `countersdoc.go`, so `doc.go` stays under the file-length cap.
The section and `PATTERN-language-table`'s registry list now cover the counter concern.
The gate template's tier comment names `vitest`.
`docs/python-hub.md`, `docs/gate-farm.md` and `docs/languages.md` name the new directories.

## Design decisions

- **Declarations, not rows.**
  A counter kind is named by a hub's tier, not by a language row, so its declarations live in Go beside the row kinds and not in `languages.yaml`.
- **`vstest` keeps optional results.**
  A `vstest` tier with no `results` keeps its console counts, as today, so the declaration marks `trx` as optional for `vstest` alone.
- **Placement facts read the format too.**
  `ResultsFileStaysLocal` and `OneInvocationPerResultsFile` bar a run only when the tier asks for a results file.
  A `vstest` tier with no results still goes to the farm, as before.
- **Recorded vitest output.**
  The three vitest JUnit files were recorded with vitest 5.1.2 under Node v22.23.5 and npm 10.9.9, from a scratch project outside the repository.
  `testdata/junit/sources.txt` names them.
  vitest records a test file that fails to load as one failed testcase whose classname and name are the file's path, so the run reads red.
  This pins the fourth of the npm and vitest facts that were left open.
- **Failed vitest tests are named by node.**
  A failed vitest test keeps the reader's `<classname>.<name>` node, such as `src/failing.test.ts.halves > breaks`.
- **No vitest contract test.**
  Unlike pytest's recordings, the vitest recordings have no contract test that re-records them.
  Such a test needs Node and vitest on the machine that runs it.
  When the pytest recorder rewrites `sources.txt`, it now keeps other runners' lines.

## Tests

- `TestLoadConfig_TierCounterRulesComeFromTheDeclarations` (`internal/gateslot`) drives each declared kind through every results format and `test_cache`, with the expectations read from its declaration.
  The removed `TestLoadConfig` rows were the ones this test now covers.
- `TestKindRegistries_CoverEveryDeclaredKind` covers `counterKinds`.
  `TestStartInvocationResults_OpensTheArgsWithTheKindsWords` pins each kind's words, including `--passWithNoTests` on a vitest share only.
- `TestRunTierReadsTheJUnitFile` gains vitest rows over the recordings: passing, failing, load error and a missing file.
- `TestResultsArgsRefusal` gains the vitest `--outputFile` rows.
- `farmRunRequest`'s test checks a vitest share's farm command and the results format.
- The farm attempt rows send a vitest tier whose command stands in for vitest, needing no Node.
  It copies a recording to the path its `--outputFile.junit=` word names, and the counts come back over the results format field.
- The Python farm run test checks that the wheels land in `fetched/uv-lock` on the hub and `deps/uv-lock` on the farm, and that the old `wheels` root is removed.
- `RunBar`'s rows read the declared facts.

## Merge danger

**Door:** one-way
**Blast radius:** farm

A hub and a farm on different protocol versions refuse each other until both run the new build.
The first gate call after the upgrade removes the hub's old fetched-wheels directory, and the farm's start-up sweep removes the old `pythonwheels` cache; a revert does not bring either back, so those wheels are fetched again once.
