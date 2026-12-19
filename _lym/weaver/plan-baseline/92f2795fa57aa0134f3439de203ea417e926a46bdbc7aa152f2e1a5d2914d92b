# Card 25 — builder-caps

**Create:**
- `plan:internal/boardengine_test#TestBoardEngineTests_StayWithinTheBuilderCallCap` -> `func TestBoardEngineTests_StayWithinTheBuilderCallCap(t *testing.T)`
- `plan:internal/boardcli_test#TestBoardCLITests_StayWithinTheBuilderCallCap` -> `func TestBoardCLITests_StayWithinTheBuilderCallCap(t *testing.T)`
- `plan:internal/creelcli#TestCreelCLITests_StayWithinTheBuilderCallCap` -> `func TestCreelCLITests_StayWithinTheBuilderCallCap(t *testing.T)`

**Uses:**
- `//internal/fabricengine/builderbudget_test.go`
- `.scratch/test-cut-figures.md`

**After:**
- `8-boardengine-cut`
- `12-boardcli-cut`
- `19-creelcli-cut`
- `24-slackengine-cut`

**Intent:** D7's builder call caps, and D8's after figures.

Each goes in a new file of its own directory holding tier0 tests only: `internal/boardengine/buildercap_test.go`, `internal/boardcli/buildercap_test.go` and `internal/creelcli/buildercap_test.go`.
Each cap test is tier0, calls `t.Parallel`, and calls `scankit.RequireFixtureBuilderCap` over its own directory as `internal/fabricengine/builderbudget_test.go` does, with a named cap constant beside it.
Each cap equals the count of `internal/hubforge` and `internal/gitkit` call sites the cut leaves in the directory's test files, read from the check's own failure output run once with a cap of zero.
Each way forward names the rule table or the flow to extend:
for `internal/boardengine`, a table row of the writer, sync or replay rules or a row of the four tier1 flows;
for `internal/boardcli`, a `TestJudgeRunSettingsCaller` or `TestIntakeRules` row, or a step of `TestCLI`;
for `internal/creelcli`, a `TestCreelCLI` step on the shared hub, or a row of an `internal/creelengine` table.
A cap test fails once the directory's builder call sites exceed its cap.
`internal/boardengine/boardtest` gets none (D7), since it keeps no builder call site and the check fails a directory with none.
The three tests add about 1.5 seconds to one tier0 run.

Then, with the cap tests written, so the tree is the plan's final tip, take D8's after figures as the before figures were taken:
test lines, `wc -l` over each package directory's own `*_test.go` files, and tier1 git calls for each of the six packages, from whole-package `lym gate test --tier 1 <package>` runs in the foreground and `lym gate report`'s `package_costs` tier 1 `latest` rows of this machine.
A row counts only when its `measured` time falls inside its call; a later `measured` time or another host means another run set it, and the call runs again.
Add them under `## After` in `.scratch/test-cut-figures.md`, and carry the before and after figures and the whole rule map into this card's commit message body, so the change description states them.
A package whose tier1 cost rose past its baseline states why with `lym gate baseline raise`.
