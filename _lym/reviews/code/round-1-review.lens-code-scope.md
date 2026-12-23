```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the board entry's goal points (code-scope lens).

**Decisions.** The answer key is the decision record alone, and it has no `Added after Discussion` entries.
- G1 (#535): attach a fixer reply only to its own call and tree, or mark it as coming from an earlier call.
- G2 (#534): run `gofmt` over the files a cold fixer edits, or make the card gate check formatting.
- G3 (#533): judge the test-count budget at the batch gate, or let a card gate count the deletions later cards declare.

**Changes traced to decisions**

| # | Change | Traces to |
|---|---|---|
| 1 | `earlierReplyLine` and `fixerOutcome.note` (`detachfixer.go:45-56`) | G1, the "mark it" option |
| 2 | `doc.go` line on the reply's mark, and the reply assertions in `cardfixer_test.go` | Forced by 1 |
| 3 | `fixerformat.go`, `cardFixerKit.format`, and `settledTree` in `fixAndRerun` | G2, the "run gofmt" option |
| 4 | `settledTree` in `settleLiveFixer` (`detachfixer.go:202`) | G2: the same fixer's files, reached when an earlier run was interrupted |
| 5 | Formatting through the shipped language table instead of `gofmt` alone | G2, forced by PATTERN-code-conventions "No hard-coded choice" |
| 6 | `gate.format` also switches this formatting (`cardfixer.go`, `config.go`, `template.yaml`) | Forced by 3: the hub's existing formatting switch has to cover the new formatting commit |
| 7 | Formatting every uncommitted source file, including ones only the implementer edited | Partly G2; see finding 1 |
| 8 | `doc.go` text on formatting, `fixerformat_integration_test.go`, and the `callsAtFormat` and `treeDirs` assertions | Forced by 3 |
| 9 | `leavesTestCounts`, the `uncommitted` field in `run.go`, `TestCountNoticeLine` | G3, the "judge at the batch gate" option |
| 10 | `budgetdoc.go`, `gateslot/doc.go`, `PATTERN-test-speed.md`, and the rows in `budget_integration_test.go` | Forced by 9 |

**Decisions traced to changes**
- G1: 1 and 2.
- G2: 3 to 8.
- G3: 9 and 10. The batch call is the `card` key over every card of the batch, after the last commit (`internal/weaverengine/render.go:108`, `internal/weaverengine/strand.go:120`). That call is over a clean tree, so it still judges the count.

No decision is left unbuilt. The commits carry no `Pattern-Departure:` trailer, and none is needed for scope.

**Findings**

1. **LOW, scope**, `internal/gatecli/fixerformat.go:41-50` (`formatFixerEdits`)
   - **Summary:** the formatting covers every uncommitted path in the worktree, not only the files the cold fixer edited, which is what G2 asks for.
   - **Effect:** a file only the implementer changed, or an unrelated dirty source file, is rewritten in place whenever a fixer ran.
   - **Evidence:** `uncommitted` takes every `repo.Status` entry, with no comparison to what was dirty before the fixer. The new test pins this: `card.go` and `new/card.go` are dirty before the fixer's commit, the fixer never edits them, and both are expected formatted (`fixerformat_integration_test.go:27-34`).
   - **Mitigation:** `treeRecord` holds only path names, so the code cannot tell which already-dirty files the fixer touched. G2's other option, a formatting check in the card gate, would also reach the card's own files. The change description states the wider set openly.
   - **Fix:** either record the dirty files' content before the fixer and format only those that changed, or keep the set as a stated consequence.

**Tool calls:** none. No throwaway repository was created.
