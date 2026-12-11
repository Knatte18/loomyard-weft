```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to the Goal points in the decision record.

**Decisions** (the decision record alone is the answer key: the board entry under `## Goal`; the record has no `Added after Discussion` entries)
- G1 — `farmPrograms` counts a toolchain's programs as carried only when `farmDependencies` carries that toolchain, so a skip for a program the farm never got does not fail the gate.
- G2 — a test covers a hub that lists `typescript` with no `package-lock.json`.

**Per change**
- C1 — `farmDependencies` also returns `toolchains`, the extra languages whose dependency read succeeded; its doc comment is updated (`internal/gatecli/farmchoice.go` hunks at lines 246–291). Traces to G1.
- C2 — the `placement.toolchains` field, and the `place` closure in `placeTier` that sets it on both grant returns (`farmchoice.go:42–46`, `:110–149`). Traces to G1: it carries the carried set from the request to the result judgement.
- C3 — `placeRun` passes `placed.toolchains` to `runFarm`, which passes it to `farmPrograms`. `farmPrograms` iterates over `toolchains` in place of `cfg.Farm.Toolchains`, and the doc comments are updated (`farmroute.go:253`, `:357–414`, `:541–548`). Traces to G1.
- C4 — `TestFarmDependencies` takes the new third return value (`farmchoice_test.go:375`). Forced by C1.
- C5 — `TestFailOnCarriedToolSkips` gains an `npmLock` column and builds the programs through `farmDependencies` on a temp worktree. It adds two rows for a Go hub listing `typescript`: one without a lock, where the skip stands, and one with a lock, where the skip fails (`farmroute_test.go:279–327`). The row without a lock traces to G2. The row with a lock is the positive half of G1's behaviour in the same table test. The column edits on the existing rows are forced by the new column.

**Per decision**
- G1: built by C1, C2 and C3; C5's row with a lock pins it.
- G2: built by C5's row without a lock.

**Findings:** none. Every change traces to G1 or G2 or is forced by a traced change, and every Goal point is built.

Outside my lens: the prose that C3 makes stale is not updated in the diff. That is `internal/gatecli/farmdoc.go:225–226` and `docs/gate-farm.md:309–310`, which still say a skip fails for any language `gate.farm.toolchains` names. The code-affected-set lens owns this.

Tool calls: none. No throwaway repository was created.
