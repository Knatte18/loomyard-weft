```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to the goal points of the board entry.

**Decisions (the entry's `## Goal`; the record has no `Added after Discussion` entries)**
- **G1:** each changed Python file uses the `.venv` beside the nearest `pyproject.toml` above it. Built by C1.
- **G2:** the worktree root's `.venv` is used when none is nearer. Built by C1.
- **G3:** a project whose `.venv` is missing, as in a fresh worktree, is covered by a fallback such as `uv run ruff` or ruff on PATH. Built by C2, but only in part (finding 1).

**Changes**
| Change | Traces to |
|---|---|
| C1: per-file search and grouping by program (`ruffRuns` and the loop in `ruffOf`), with `ruffTool` removed | G1, G2 |
| C1a: the search goes on past a manifest with no ruff beside it | G1 for a workspace member with no `.venv`; none for a project whose own `.venv` lacks ruff (finding 2) |
| C2: PATH fallback, its `hasVenv` condition and `isDirectory` | G3 |
| C3: `formatter.tool` folded into `runs`, with `toolRun.program`, `toolSkip` and `singleRun` | forced by C1, since the program now differs by file |
| C4: `rustfmtTool` becomes `rustfmtRuns` | forced by C3; same program, arguments and note |
| C5: "N of M python files were not formatted" note | forced by C1, since the old text is false for a partial skip |
| C6: `ruff_test.go` and the new subtest in `step_integration_test.go` | forced by C1, C2 and C5 |
| C7: `docs/languages.md`, `doc.go` and the `langtable.go` comment | forced by C1 and C2 |

No change is wholly untraced, and no goal point is wholly unbuilt. Using PATH instead of `uv run ruff` is within G3, which offers either.

**Findings**

1. **MEDIUM, scope, `internal/sourceformat/ruff.go:83`**
   - **Summary:** the PATH fallback is refused for a project whose own `.venv` is missing when any searched directory above it has a `.venv` without ruff.
   - **Case:** the root has a `.venv` without ruff, and `app/pyproject.toml` has no `app/.venv`. At `dir == "."`, line 76 sets `hasVenv`, so line 83 returns the skip before `exec.LookPath` at line 86. The files stay unformatted and the note is still posted, although ruff is on PATH.
   - **Why it matters:** G3 asks for the fallback when "a project's `.venv`" is missing, not when every `.venv` above it is missing too.
   - **Evidence:** `ruff.go:71-85`. No case in `ruff_test.go` has this layout.
   - **Fix:** base the condition on the nearest project's own `.venv`, and bring the comment, `doc.go`, `docs/languages.md` and the change description into line.

2. **LOW, scope, `internal/sourceformat/ruff.go:71-77`**
   - **Summary:** a project whose own `.venv` exists but lacks ruff is formatted with the ruff of an outer project or the root, which the entry does not ask for.
   - **Why it matters:** G1 names the nearest project's `.venv`, and G2 allows the root's only "when there is none nearer". The stated reason, uv workspace members sharing the root's `.venv`, covers only a member with no `.venv`. It also conflicts with the function's own comment that a `.venv` without ruff "says nobody chose ruff for the file".
   - **Evidence:** `ruff.go:55-57` and `ruff.go:71-77`.
   - **Fix:** end the search with a skip at a project whose own `.venv` exists without ruff, or state the reason for this case.

**Tool calls:** none. No throwaway repository was created.
