---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: handler
    location: internal/sourceformat/step_integration_test.go:142
    summary: "The new subtest AProjectInASubfolder_IsFormattedByItsOwnRuff is generated on Windows and skipped inside t.Run, which PATTERN-test-speed forbids for a subtest bound to one OS"
    fix: "In internal/sourceformat/step_integration_test.go, delete the runtime.GOOS check and its t.Skip from the body of the subtest AProjectInASubfolder_IsFormattedByItsOwnRuff, and wrap that whole t.Run call in `if runtime.GOOS != \"windows\" { ... }`, with a comment above the if saying that the stand-in formatter is a shell script. The assertions stay as they are. The runtime import stays in use. The older subtests of the file that skip the same way are outside this diff and need no change."
  - id: F2
    severity: MEDIUM
    class: design
    origin: "lens:code-correctness"
    location: internal/sourceformat/ruff.go:76
    summary: "A worktree root .venv without ruff turns off the PATH fallback for a nested project whose own .venv is missing, even when the root is no Python project, so its files stay unformatted"
    fix: "In ruffOf in internal/sourceformat/ruff.go, count a .venv only beside a manifest: change line 76 to `hasVenv = hasVenv || isProject && isDirectory(filepath.Join(full, venvName))`. Leave the lookup of the root's ruff as it is. Bring the texts into line. (1) In the ruffOf comment, say that the ruff on PATH stands in only for a file in a project when no manifest above it has a `.venv` beside it, and that a `.venv` without ruff beside such a manifest, or a file outside any project, gets no stand-in. (2) In internal/sourceformat/doc.go line 14, say that a project takes the ruff on PATH when no `pyproject.toml` above the file has a `.venv` beside it. (3) In the formatter row of docs/languages.md, line 196, replace `from PATH for a project with no .venv beside any of those` with the same condition. (4) In _lym/landing/summary.md, change list item 3 and the bullet `PATH is used only for a project with no .venv at all` with the sentence after it to the same condition. Cover the case in the existing row AProjectWithNoVenv_TakesTheRuffOnPath of TestRuffRuns in internal/sourceformat/ruff_test.go by adding \".venv/pyvenv.cfg\" to its present files, with no new row. Unverified: that this row fails on the code before the fix; run it once before changing ruff.go."
  - id: F3
    severity: LOW
    class: consistency
    origin: "lens:code-affected-set"
    location: internal/sourceformat/format.go:123
    summary: "The comments of Format and Outcome.Notes still describe one note per language, while a language can now have some files skipped and one note per skip reason"
    fix: "In internal/sourceformat/format.go, reword two comments. At line 123, replace `A language whose program is missing or fails gets a note; a failed program's rewrites so far stand.` with `Files whose program is missing get one note per reason, and a program run that fails gets one; a failed program's rewrites so far stand.` At line 105, replace `Notes are one line per language or file whose formatting was skipped or failed, naming why.` with `Notes are one line per file, group of files or program run whose formatting was skipped or failed, naming why.`"
---

The diff makes the change the task asks for.
Each Python file takes the ruff of its nearest project, then the root's, with ruff on PATH as the fallback.
The other formatter kinds keep their programs, arguments and notes.
`lym gate test` passed over `internal/sourceformat` and `internal/langtable` at `tier0`, and over `internal/sourceformat` at `tier1`.
F2 comes from reading the code; I did not run that layout.

### [BLOCKING] The new subtest skips on Windows from inside `t.Run`

**Location:** `internal/sourceformat/step_integration_test.go:142`

**Issue:** `pattern/PATTERN-test-speed.md`, under "No test skips by design", says: "A table row or subtest bound to one OS is not generated on another; the loop passes over it before `t.Run`."
The new subtest starts on Windows and then calls `t.Skip` because `runtime.GOOS` is `windows`.
Older subtests in the same file do the same, but the rule covers what this diff adds.
The severity comes from this round's rule that every violation of a listed constraint is BLOCKING.
The effect is limited to a skip line in a Windows gate log.

### [MEDIUM] A root `.venv` without ruff blocks the PATH fallback for a nested project

**Location:** `internal/sourceformat/ruff.go:76`

**Issue:** The loop in `ruffOf` visits the worktree root even when the root holds no `pyproject.toml`.
Line 76 then sets `hasVenv` from the root's `.venv`, and line 83 returns the skip before `exec.LookPath` runs.
Take `a/pyproject.toml` with no `a/.venv`, a root `.venv` that holds only pytest, and ruff on PATH.
`a/x.py` stays unformatted, and the note the task complains of is still posted.
The task's Expected section asks for a fallback when "A project's `.venv` may be missing in a fresh worktree", and that is the case here.
The code-scope lens reported the same defect.
Its fix would look only at the nearest project's own `.venv`.
That would also give PATH's ruff to a uv workspace member whose shared `.venv` has no ruff, so the `fix` key takes the narrower condition.

### [LOW] Two comments in `format.go` still describe one note per language

**Location:** `internal/sourceformat/format.go:123`

**Issue:** `Format`'s comment says a language whose program is missing gets a note, and `Outcome.Notes` at line 105 says one line per language or file.
`runTool` now adds one note per skip, and `ruffRuns` makes one skip per reason, so one language can have several notes while some of its files are formatted.
The diff corrected the matching sentence in `doc.go` and left these two.

## Rejected

- code-scope finding 2, a project whose own `.venv` lacks ruff takes an outer or the root's ruff: before this diff the root's ruff formatted every Python file, such a project's included, so stopping the search there would take formatting away from files that have it today.
- `venvName` repeats the value of `pythonimpact.VenvDirName`: the base already spelled `.venv` in this package, and sharing the constant would make the formatter import a package that implements a scope kind.
- The hand-written ruff script in the new subtest as a forbidden stand-in: the format step reads only the program's exit code and whether a file's bytes changed, never what the program wrote.
- `TestRuffRuns` as a per-helper test: no test of the public surface covers the workspace, PATH or `.venv`-without-ruff cases, so it duplicates none.
- PATH in place of `uv run ruff`: the task offers either as the fallback.
