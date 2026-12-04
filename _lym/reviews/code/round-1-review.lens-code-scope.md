```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff's changes to the decisions in the record (code-scope lens).

**Decisions** (a decision record alone; the `## Goal` points plus the one added entry):
- G1: a missing-program skip stands only while the farm doesn't carry the program, so a skip for a program the farm carries fails the pass.
  - Built by C1, C2 and C3.
- G2: no language named in code; the list comes from the farm or a config key.
  - Built by C1 and C3. `farmPrograms` builds the list from `gate.farm.toolchains` and the scoper's language.
  - Each language's program is a row in the `farmwire` table keyed by language, which is the shape `PATTERN-code-conventions` allows.
- G3: run the three .NET farm tests inside a farm run once; each either passes or skips with a reason naming why a nested test farm cannot start.
  - No diff hunk; it is carried out by a run. `.lym/gate/detach/2325b44126cfa4e0/1796383093971219434-780291/stderr` shows the run.
  - tier1 on `farm:septim`: 7 passed, 0 skipped.
  - tier2 on `farm:septim`: 1 passed and 1 skipped. The skip reason is `lymbin: a root-mode farm needs newuidmap, which is not on PATH`, which names why a nested root-mode farm cannot start.
  - No added skip was needed, so the diff leaves the tests unchanged.
- A1 (added entry): run the named upkeep call on the farm once, at most once more, include tier2, and leave the dpkg-lock failure alone.
  - Carried out by the same run.
  - `request.json` shows `--gate=upkeep ./internal/gatecli -- -run ^(three tests)$`. tier2 ran, and only one run is recorded.
  - The diff carries no dpkg-lock change, and `summary.md` marks that failure out of scope.

**Changes**:
- C1 `internal/farmwire/dependency.go`, the `programs` table and `Language.Program`: traces to G1 and G2.
- C2 `internal/gatecli/counters.go`, `missingProgramPatterns` and `skippedProgram`: traces to G1.
- C3 `internal/gatecli/farmroute.go`, `farmPrograms`, `failOnCarriedToolSkips` and the wiring in `runFarm`: traces to G1 and G2.
- C4 `internal/gatecli/farmroute_test.go`, `TestFailOnCarriedToolSkips`: forced by C2 and C3.
- C5 `docs/gate-farm.md`, `internal/gatecli/farmdoc.go` and the `runFarm` doc comment: forced by C3, since the documented placement behaviour changed.
- C6 `contracts/stencils/beam/beam-fragment-board-tidy-upkeep.md`, the new `bug` note bullet: forced by C3.
  - The stencil tells the upkeep agent to file a note for each failure, but its bullets covered only failing tests and refused calls.
  - A run that fails with no failing test, as C3 now causes, would otherwise have no note rule.

**Findings:** none. Every change traces to a decision or is forced by one, and every decision is built by the diff or by the recorded farm run.

No tool calls made; no throwaway repository created.
