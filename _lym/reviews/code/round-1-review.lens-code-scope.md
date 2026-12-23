```yaml
lens: code-scope
outcome: reported
```

Task: trace every change in the diff to the decision that asks for it (lens code-scope).

**Changes, each with the decision it traces to**
1. `lym rewrite new`, its task stencil and stencil registration, including `run_settings sampler.code_review: false`: goal "`new`" and "no Code-Review". The `--slug` flag is part of this verb, as the way past a taken slug.
2. Orch role sentence: goal "The orch role gets one sentence".
3. `lym rewrite divide`, `divide.go`, the worker stencil and `lymdirs.RewriteDirName`: goal "`divide`", and the worker rules under "Instructions".
4. `lym rewrite check` and `check.go`: goal "`check`".
5. `comments.go`, `grammar.go` and the direct requirements in `go.mod`: goal "only comments and docstrings changed", with the scanner and the shared tree-sitter walk.
6. `langtable` comment kinds, the `languages.yaml` rows, `docs/languages.md` and `pattern/PATTERN-language-table.md`: forced by change 5 through PATTERN-language-table.
7. `Effort`, `ToolFileEdit`, `ToolSkill` and `Skill` in shuttle's transcript reading: goal "Reads of a transcript go through shuttle's interface", and forced by change 4.
8. `rewrite-coordinator-spec.md`, its registration and the `specs_test.go` name list: goal "one shipped text for the coordinator". The test edit is forced.
9. `TestRewriteFilesDividesAndChecks` and `TestCommentsOnlyTellsCommentsFromCode`: goal "Two tests". The two `TestMain` files are forced by the test-isolation rule.
10. `cmd/lym/main.go`, the sandbox-coverage entry and the tree-sitter link entries: forced by the new module and its grammar link.
11. `docs/overview.md`: goal "Done when". The `README.md` row is a doc edit forced by the new verb.
12. `internal/hubview/run_test.go`, dev-port retry: **none**. No traced change touches `hubview`. The `Loosened-Check:` trailer explains the loosening, not the scope.

**Decisions, each with the changes that build it**
- Size, at most 1,500 changed lines: met. `git diff --numstat` gives 1485 + 14 = 1,499.
- Two tests: 9. No other top-level test was added.
- `new`: 1. Orch sentence: 2.
- `divide` (round, include/exclude, model, target, defaults, 1.25 rate over 20,000, one block per file, areas, generated files, plan file, printed prompt/model/effort): 3.
- `check` (model and effort, skills before first edit, files read, comments only, peak context, writes nothing): 4, 5, 7.
- Coordinator text: 8 for all of these:
  - agreement with the operator
  - pilot before any lead
  - leads on `sonnet[medium]`, 6 at once, up to 20 workers and one area each
  - skills for every agent
  - lead runs `check`
  - commit after a fresh sample check, and rerun of a bad area
  - `lym fabric merge-in` between areas
  - gate at the end, no code review
- Worker rules (only its block's comments, no code change, no writing git command, report contradictions): 3, in `rewrite-template-worker.md`.
- Done when (tests, overview entry, description with production and test lines apart): 9, 11, and `summary.md` "## Size", where 307 test lines match 301 + 6. I did not run the tests.
- Added entry "Agents sort out a crashed or failed block, without a procedure": 8, section "A block that fails". It gives no put-back or rerun procedure, and no code handles the case.

**Findings**

1. **LOW, class `scope`**
   - **Location:** `internal/hubview/run_test.go:340`
   - **Summary:** The dev-server port retry in `TestRun/DevServeKeepsItsOwnPortAndTheDevMarks` traces to no goal point or added entry, and no change in this diff forces it.
   - **Evidence:** diff piece `008-internal-hubview.diff` (`@@ -337,11 +337,23 @@`) is the only `hubview` hunk, and the record's `## Goal` names only the rewrite tool. Commit 088fafe66 carries only a `Loosened-Check:` trailer, about a port collision in an unrelated test.
   - **Cost:** about 20 of the 1,499 changed lines under the 1,500 cap.
   - **Fix:** restore the file to its text at the review base, and drop its bullet under `## Tests` and adjust the `## Size` figures in `_lym/landing/summary.md`. The port race would then need a board note of its own.

**Tool calls:** none. My inherited context held everything the procedure needed. I created no throwaway repository.
