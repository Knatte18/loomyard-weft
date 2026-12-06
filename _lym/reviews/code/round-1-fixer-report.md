---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

F2 is a `decision`-class finding held by the parent, so this report leaves it out.

## Changes

- F1, commit 3cae73a33: re-recorded the five JUnit files from a real pytest 9.1.1 run through `lym gate test --tier 1 ./internal/gatecli -- -run TestPytestJUnitContract -record-junit -count=1`, with a `python3` that has pytest first on `PATH`.
  - Both unverified facts held: the tier's args reached the test binary after `--`, and the test's `t.TempDir` path holds no weft token (`grep -c weft` is 0 on every recording).
  - The first call skipped, since the system `python3` has no pytest.
    I made a venv under `.scratch` from the committed wheels with `uv pip install --no-index`, and put it first on `PATH` for the second call.
  - The second call reused the first run's cached result, so `-count=1` made the gate run it.
  - Pytest's bytes are unedited, and `sources.txt` came out identical.
  - `internal/gatecli/junit_test.go` now expects the recorded path, the python3.12 `importlib/__init__.py:90` frame, and the same 52 carets.
  - `TestReadJUnitResults` passes in tier 0, 7 of 7.
  - Red-check: not run separately.
    The edit only copies recorded text into the expectation, and the old expectation fails against the new recording by construction.
- F3 and F4, commit b7a043c33, one file:
  - `requireManagedPython` captures uv's stderr.
    It skips only when stderr holds "No interpreter found", the text uv 0.13.9 printed for `uv python find --managed-python --no-project '>=3.99'`, and puts uv's stderr in the skip message.
    Any other error fails with `t.Fatalf` naming the command and stderr.
  - The gate closure calls `t.Fatalf` with the gate's output when the run record list is empty.
  - `go vet ./internal/gatecli` is clean.
  - Red-check: not run.
    The test is tier 1 and needs a farm listener, and the one run the orch allowed has not been granted (see F2).
    Both changes sit on branches a passing run never takes.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.
  It noted the same unchecked `records[len(records)-1]` in four other farm test files outside the review's range and raised nothing.

## Disputed

None.

## Deferred

None.

## Rulings

None.
