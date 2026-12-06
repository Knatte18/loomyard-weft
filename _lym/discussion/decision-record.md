## Goal

```markdown
## Goal

Cover the Python farm path and the gate's JUnit reading with real pytest output, now that `python-farm` has landed and the hub allows Python (`shuttle.deny_python: false`, operator, 2026-12-06).

## What to build

### Tier1 farm round-trip test for a python hub

- `python-farm` built the python farm language without its tier1 round-trip test.
- The test runs a python hub's `shared_build` tier on a test farm with a uv-managed CPython,
  the `gate.build` that `docs/python-hub.md` documents, and a lock of one small wheel.
- It reads its counts from the returned JUnit file.
- It serves pytest and its wheels from a local index the test runs itself.
- Where the machine has no uv-managed CPython, the test skips and names what it lacks.

### Real pytest JUnit recordings

- Record, with a real pytest run, a JUnit file of a failed parametrized method of a Test class under an inner rootdir,
  and a same-named test in another module.
- Add the files under `internal/gatecli/testdata/junit`, with their lines in `sources.txt`, and add rows to the call test that read them,
  covering `junitNamesTest`'s class, parametrized-id and other-module matching.
- `sources.txt` says the four current recordings were rebuilt without a pytest run: record those four again from real pytest runs too.

## Measurement calls (orch, 2026-12-06)

The writer may run pytest directly to make the recordings, and run the new tier1 test through `lym gate test` up to 4 times, one at a time in the foreground.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 2)
  - F2 (class design, severity BLOCKING, open in rounds 2)
  - farm-roundtrip-test-never-passed (class decision, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
