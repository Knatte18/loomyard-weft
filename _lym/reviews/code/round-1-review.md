---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/gatecli/testdata/junit/collection-error.xml:1
    summary: "Commit a4f207 hand-edited the run's path in collection-error.xml and passed.xml to a made-up /home/user/rec2/suite, so two recordings are no longer what pytest wrote, against PATTERN-test-stand-ins and the board entry's real-run ask"
    fix: "Record collection-error.xml and passed.xml again from a real pytest run in a directory whose path holds no weft token, and keep pytest's bytes unedited. One route is TestPytestJUnitContract's record mode, which copies the suite into a t.TempDir and rewrites the recordings and sources.txt, run through `lym gate test --tier 1 ./internal/gatecli -- -run TestPytestJUnitContract -record-junit`. Unverified: that the tier's {args} land after the package so go test passes -record-junit to the test binary, and that the test's TempDir path holds no weft token. Check both before you commit. The orch's measurement call also lets you run pytest directly from such a directory. Then set the expected ImportError line in TestReadJUnitResults (internal/gatecli/junit_test.go:57) to the path the new recording holds. Re-record class-parametrized.xml, failed.xml and no-tests.xml in the same run only if the record mode rewrites them, and keep sources.txt as the run writes it. Once the files are pytest's own, the claims in _lym/landing/summary.md and commit 206194069 that the recordings are what real pytest runs wrote hold again; leave that text unchanged."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: handler
    location: internal/gatecli/farmpython_integration_linux_test.go:209
    summary: TestFarmRunOfAPythonFixtureReadsTheJUnitFileTheFarmReturns has never passed in its committed form, and the change description says it has not run since the last commit changed it, after the run budget the orch allowed was used for the fixes
    fix: "Leave the test as it is and defer this finding to the run's parent. The board entry's measurement call allows up to 4 runs of the new tier1 test through `lym gate test`, and the summary's Verification section shows them spent on fixing the anchor .venv, the listener's home and the command comparison. The parent decides between two choices. Allow one more foreground run, `lym gate test --tier 1 ./internal/gatecli -- -run TestFarmRunOfAPythonFixtureReadsTheJUnitFileTheFarmReturns`, so the round-trip is seen green. Or accept the test as landed unrun, with the summary's Verification section saying so, as it does now."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmpython_integration_linux_test.go:198
    summary: requireManagedPython skips on any failure of `uv python find --managed-python` and always says no uv-managed CPython exists, so a uv too old for the flag or a broken uv is misreported and uv's stderr is lost
    fix: "In requireManagedPython, capture the command's stderr into a bytes.Buffer. Skip only when uv's failure says it found no interpreter, and put uv's stderr in the skip message beside the named prerequisite. Fail the test with t.Fatalf on any other error, naming the command and its stderr. Unverified: the exact wording uv 0.13.9 prints when no managed interpreter matches; read it from a run of `uv python find --managed-python --no-project '>=3.99'` before you match on it. Otherwise keep the skip on every error and put uv's stderr in its message."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmpython_integration_linux_test.go:255
    summary: The gate closure indexes records[len(records)-1] without checking that a record exists, so a gate call that exits 1 before any run record is written panics and aborts the package's test binary instead of reporting the gate's output
    fix: "In the gate closure of TestFarmRunOfAPythonFixtureReadsTheJUnitFileTheFarmReturns, after `records := rig.records(t)`, add `if len(records) == 0 { t.Fatalf(\"gate test %q exited 1 and left no run record; it printed:\\n%s\", args, out) }` before the return."
---

The answer key is the board entry under `## Goal` in the decision record.
The record has no `Added after Discussion` entries, and its other sections are empty.
The range is `bf54a3bdd..HEAD`: four commits, all test code and testdata under `internal/gatecli`.

Ground truths checked:

- The README's SHA-256 values match `sha256sum` of the five committed wheels.
- `docs/python-hub.md:54-59` holds the build block the test parses, and its command contains no `"`, so it stays valid inside the flow value the test writes.
- No step reaches PyPI.
  `UV_DEFAULT_INDEX` points uv's lock, build and install at the `httptest` index.
  The listener fetches wheels from the URLs the lock names (`internal/farmlisten/uvlock.go:494`), which are the local index's.
- `listenerEnv` is set only by the new test, so every other farm test's `pair` call gets the same environment as before.
  Each rig has its own hub and listener, so the machine's `UV_PYTHON_INSTALL_DIR` reaches no other test.
- `uv python find` does not honour `UV_PYTHON`: on this machine, `UV_PYTHON=/usr/bin/python3 uv python find` still printed the managed CPython.
  So passing all of `uvEnv` to the listener does not bypass the anchor `.venv` the listener reads in production.
- The new red-first rows distinguish what they claim.
  A matcher that ignored the module would mark the other module's failure red and exit 0.
- No `Loosened-Check:` is needed.
  The `CollectionError` row gains lines, and the farm test's dropped command comparison is in a file new to the range.
- `//lym:only upkeep` is required only of a test that builds a .NET project, so its absence on the Python test is correct.

### [BLOCKING] Two JUnit recordings carry a hand-written path

**Location:** `internal/gatecli/testdata/junit/collection-error.xml:1`, with `passed.xml:1` and `junit_test.go:57`

**Issue:** `git show a4f207cb9` replaces the recorded path `/home/knatte/Code/loomyard-LYMHUB/python-real-pytest-weft/.lym/scratch/rec2/suite/...` with `/home/user/rec2/suite/...` in both recordings and in the reader test's expectation.
`PATTERN-test-stand-ins` says a recording of an outside thing is "recorded from the real thing, never written by hand", and a test "writes no new content into one".
The board entry asks that the four recordings be recorded again "from real pytest runs".
`sources.txt` names a bare `python3 -m pytest` run, and that command cannot produce these bytes.
The change description and commit 206194069 also claim the files are what real pytest runs wrote, so they are wrong while the edit stands.
The code-scope lens raised the same defect at MEDIUM `scope`, and the code-affected-set lens raised the description claim as a separate MEDIUM `consistency` finding.
Both are merged here: the instructions make every violation of a listed constraint BLOCKING, and re-recording fixes the description claim too.

### [MEDIUM] The farm round-trip test has not passed in its committed form

**Location:** `internal/gatecli/farmpython_integration_linux_test.go:209`

**Issue:** The summary's Verification section says the last run "passed every assertion but the command comparison, which the last commit removes. The test has not run since that commit."
The test is the board entry's first deliverable, and nothing in the range shows it passing.
The orch capped runs of it at four, so another run is the parent's call, not the fixer's.

### [LOW] The managed-CPython skip misnames a uv failure

**Location:** `internal/gatecli/farmpython_integration_linux_test.go:198`

**Issue:** Every error from `uv python find --managed-python` leads to "this machine has no uv-managed CPython", and uv's stderr is dropped.
`PATTERN-test-speed` says a skip names the prerequisite the host lacks.
A uv that rejects the flag, or a broken uv, makes this skip name the wrong one.

### [LOW] An empty record list panics the gate closure

**Location:** `internal/gatecli/farmpython_integration_linux_test.go:255`

**Issue:** If the gate exits 1 before any run is recorded, for example from a refusal or a build that fails first, `records[len(records)-1]` panics.
A panic in a parallel test aborts the whole `gatecli` test binary and hides the gate's output, which the closure has in hand.

## Rejected

- The code-scope lens's MEDIUM `scope` finding on the hand-edited recordings duplicates F1 and is merged into it.
- The code-affected-set lens's MEDIUM `consistency` finding on the change description's real-run claim describes the same defect as F1, which fixes it, and is merged into it.
- The `/usr/lib/python3.14/importlib/__init__.py:88` frame and the `Neve` hostname in the recordings are real pytest output, not edits, and the reader test reads the committed file. They are not defects.
- Committing about 1.8 MB of PyPI wheels is within scope: the board entry asks the test to serve pytest and its wheels from a local index, and the summary explains why uv's cache cannot supply wheel files.
