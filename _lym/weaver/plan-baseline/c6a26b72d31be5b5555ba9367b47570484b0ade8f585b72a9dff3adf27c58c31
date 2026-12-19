# Card 1 — boardengine-hold-judgement

**Create:**
- `.scratch/test-cut-figures.md`
- `plan:internal/boardengine#judgeHoldWrite` -> `func judgeHoldWrite(holds []Hold, sameMachine func(a, b string) bool, hold Hold) (standing *Hold, repeated bool)`
- `plan:internal/boardengine#TestJudgeHoldWrite` -> `func TestJudgeHoldWrite(t *testing.T)`

**Edit:**
- `internal/boardengine#WriteHold`

**Uses:**
- `internal/boardengine/doc.go`

**Intent:** First, before this card edits any file, record D8's before figures on the tree as it stands.
For each of `internal/boardengine`, `internal/boardengine/boardtest`, `internal/boardcli`, `internal/creelengine`, `internal/creelcli` and `internal/slackengine`:

- its test lines, `wc -l` over the package directory's own `*_test.go` files;
- its tier1 git calls, from one whole-package `lym gate test --tier 1 <package>` run in the foreground,
  read at once from `lym gate report`'s `package_costs` tier 1 `latest` row of this machine.
  The row counts only when its `measured` time falls inside that call;
  a later `measured` time or another host means another run set it, and the call runs again.
  A package that holds no tier1 test records that it has none.

Write the figures to `.scratch/test-cut-figures.md` under a `## Before` heading, one row per package, and add an empty `## Rule map` heading that the flow and cut cards fill.
The file is a transient draft under the git-ignored `.scratch/`, so no commit carries it; the last card reads it into the change description.

Then move `WriteHold`'s standing and repeat judgement (`internal/boardengine/holdwrite.go:67-79`) into the pure `judgeHoldWrite`, per D1 and D3.
It walks `holds` in order and returns the first hold whose machine `sameMachine` does not match `hold.Machine` as `standing`, with `repeated` false;
with none such, `repeated` reports whether a held hold has the same kind and the same subjects, in order, as `hold`.
`WriteHold`'s write closure calls it with `store.holds`, `store.machines.sameMachine` and the hold after `store.Load`,
returns with `result.Standing` set for a standing hold and writes nothing for a repeat, so the reads and their order are unchanged (D2).
Its doc comment stays true as written.

`TestJudgeHoldWrite` is a tier0 table test in the new internal test file `internal/boardengine/holdjudge_test.go`, with literal holds and a `sameMachine` stub that maps a former name to its machine.
Rows: no hold stands; another machine's hold stands and is returned; a former name of this machine reads as the same machine; the same kind and subjects repeat; the same machine with another kind is appended; the same machine with other subjects is appended;
another machine's hold after one of this machine's still stands.
It adds about 0.1 seconds to one tier0 run.
It holds the judgement `TestHoldWrites`' subtest `AnAdoptItsFixItsClearAndAPlainHoldEachLandOnOriginBeforeTheyReturn` proves through a pushed hub at `holdwrite_integration_test.go:150-168`.

**ImpactSummary:** One exported writer keeps its signature and behaviour; the judgement moves into one unexported function in the same file, with no caller outside `WriteHold`.
