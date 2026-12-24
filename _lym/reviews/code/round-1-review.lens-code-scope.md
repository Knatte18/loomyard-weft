```yaml
lens: code-scope
outcome: reported
```

Task: trace every change in the diff to the board entry's goal points, and every goal point to a change (lens `code-scope`).

**Goal points**
- G1: check each listed comment and correct the false ones.
- G2: leave a true comment as it is.
- G3: where the code is wrong, report it as a bug and change neither.
- A1 (added entry): comments and docstrings only, no code line.

**Per change: the decision it traces to**

| Change | Traces to |
|---|---|
| `discussionparser/carryover.go`, blank line before the entry | G1, long-01 |
| `kwinplace/doc.go`: script lock, off-mode home, "never shows" | G1, long-01 (doc.go:8, :44, :51) |
| `kwinplace/doc.go`, "while its home is still a desktop" | Forced: same claim as homeread.go:118 |
| `kwinplace/flow.go`, `disarmed` | G1, short-01 |
| `kwinplace/homeread.go`, `movedWindow` and `planMovedWindows` | G1, short-01 and long-01 |
| `kwinplace/homeread.go`, `RecordMovedHomes` | Forced: same claim as homeread.go:118 |
| `kwinplace/places.go`, `updatePlaces` | G1, long-01 |
| `kwinplace/report.go`, `retile.go`, `planner_test.go`, `runner_test.go` (three comments) | G1, short-02 (retile and planner also in long-01) |
| `weaverengine/git_test.go`, `journal.go`, `record.go` `commitRecords` | G1, short-02 |
| `weaverengine/reset.go`, `Reset` refusals and marker | G1, long-02 |
| `weaverengine/reset.go`, `resetRefusal` and `ResetResult.Finished` | Forced: copies of the two `Reset` claims |
| `weaverengine/resume.go`, `run.go` (`planDirDisplay`, `finishRun`), `run_test.go` | G1, short-03 |
| `weaverengine/run_fixture_test.go`, `drop` and `dropped` | G1, short-03 and long-02 |
| `weaverengine/verify.go`, `RunDeps` | G1, short-03 |
| `weaverengine/verify.go`, `runVerify` and `Halts` | G1, long-02 |
| `yamlengine/follow.go`, unit descent | G1, short-03 and long-02 |
| `yamlengine/layers.go`, header and template sentence | G1, short-03 |
| `yamlengine/layers.go`, `SetSparse` open-map entry form | Forced: same claim as set.go:120 |
| `yamlengine/move.go` | G1, long-02 |
| `yamlengine/resolve.go`, `set.go` (`KV`, `Unknown`, `SetValues` twice, the in-body comment) | G1, short-04 |

No change traces to none.

**Per decision: the changes that build it**
- **G1:** every row above. Each listed item is either changed or covered under G2.
- **G2:** these listed items are unchanged, and the code supports each old comment:
  - `partsplice.go:1` and `:43`: the list itself judges both as holding.
  - `homeread.go` `parentOf` line: it describes a parameter of `planMovedWindows`, directly below it (`homeread.go:123-124`).
  - `render.go:3`: "the attempt" is the strand, whose prompt already carries the journal (`render.go:94`, `:254`).
  - `record.go:25`: a failed plan rewrite or fingerprint restamp inside the post-batch checks does reach `outcomeFault` (`runplan/postbatch.go:276-291`, `record.go:102-104`). The failed state save the list cites is another path, which the comment does not claim.
  - `record.go:79`: the comment already says "when one parsed".
  - `reset.go:46`: "the plan file name" names the parameter `name`.
  - `state.go:152`: a save through `internal/state` keeps the undeclared keys.
  - `follow.go:55`: the sentence is about the template's comments, which `copyWithoutComments` clears (`follow.go:163`, `:183`, `:186`).
- **G3:** no change builds it. The change description says no such case was found, and my trace turned up no listed item that needs one.
- **A1:** every hunk is a comment line; no code, message or test line differs.

**Findings:** none.

**Tool calls**
1. Read `PostBatchChecks` in `internal/runplan/postbatch.go`, the package's write calls and the uses of `outcomeFault`. My context held only the call site, and the `record.go:25` item turns on whether a write inside those checks can end in the fault outcome.

No throwaway repository was created.
