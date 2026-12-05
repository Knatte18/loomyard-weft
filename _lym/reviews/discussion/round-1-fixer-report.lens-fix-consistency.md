```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the round-1 change set agrees with the sibling decisions, criteria and cross-references it touches.

1. **LOW, D5's first paragraph:** "a `.venv` … made by `gate.build` with uv, which every tier reaches through `shared_build: true`" was not updated to match its twin in D4.
   D4 now says red-first's tier runs skip the shared build, and D1 says the same: "Red-first runs the shared build under the dotnet row and not under the python row (D4)".
   D5 still says every tier reaches the `.venv` through the shared build. It should say that red-first reaches it through D4's link instead.

2. **LOW, D8's farm bullet:** "what keeps a run local (D6, D7)" was not updated after D3 gained a new path back to this machine.
   D3 now says a farm attempt whose JUnit file is missing or larger than 32 MiB has no verdict, so the tier runs again on this machine.
   D3's Bound adds that a suite with a larger file runs locally after each farm attempt.
   D8's list of what the doc states does not name that bound (D3).

3. **LOW, Open risks, new second bullet:** "The tier0 toolchain test's recorded `.venv` … observe[s] them first" does not match the D6 tier0 acceptance row it points at.
   That row tests a fixture: "a `.venv` interpreter linked into an install under `uv python dir` resolves to that install". It does not record a real uv-made `.venv`.
   Under `PATTERN-test-stand-ins` in Constraints, only a recording taken from a real uv run would observe the fact.
   The risk names a test that the criteria do not ask to observe it. Either the D6 row asks for a `.venv` recorded from a real `uv venv` over a managed CPython, or the risk names only the tier1 farm test.

4. **LOW, D4 tier0 acceptance row:** "a changed source module that only a test file imports keeps the base's text" does not say where the module lies.
   Under D4's new rule, a source module inside a test-side directory keeps the head's text, and D4's own Bound says so.
   The row should place the module outside every test-side directory, such as under `src/`, so it agrees with the rule it pins.

The changes to D1, D2, D3, D6, D7, D9, the Constraints and the support log's round-1, ledger and rejected entries agree with their siblings.

Tool calls: none. My context already held the changed record, the support log and the review. No throwaway repository was created.
