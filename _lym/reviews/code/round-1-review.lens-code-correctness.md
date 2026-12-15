```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over `a2eada7b3`, a step-by-step trace of each function and branch the diff changes. I traced by reading and ran no test.

**Cases run**

`ruffOf`
- `a/src/x.py` with `a/pyproject.toml` and a ruff in `a/.venv`: skips `a/src`, returns `a`'s ruff. Correct.
- `top.py` at the root, root ruff present, no manifest: returns the root's ruff. Correct.
- `ws/member/x.py`, member manifest without a venv, `ws` venv with ruff: returns `ws`'s ruff. Correct.
- `a/x.py`, no venv for `a` or at the root, ruff on PATH: returns the PATH ruff. Correct.
- Same, but `LookPath` fails (including a relative PATH entry, which returns `ErrDot`): returns the reason naming `a/.venv/bin/ruff` and PATH. Correct.
- `a/x.py` with `a/.venv` but no ruff in it: skipped, names `a/.venv/bin/ruff`. Matches the stated design.
- `a/x.py` with no `a/.venv`, and a root `.venv` without ruff: skipped, PATH never tried. **Not correct, finding 1.**
- `top.py` with no manifest and no root venv: reason is `.venv/bin/ruff is absent`, the old text. Correct.
- `.venv` as a dangling symlink, or `pyproject.toml` as a directory: each counts as absent. Correct.
- Loop end: every relative slash path reaches `.`, so it terminates.
- Windows: uses `.venv/Scripts/ruff.exe`, converted through `FromSlash`; the reason keeps slashes. Correct.

`ruffRuns`
- Nil files: returns nil runs and nil skips. Correct.
- Interleaved files of two projects: one run per program, in first-seen order. Correct.
- Two files with one reason: one skip with count 2. Correct.

`singleRun`
- Program found: one run over all files. Correct.
- Reason only: one skip counting all files, so the old note text is kept. Correct.
- Neither (no `package.json`): nil, nil, so no note. Correct.

`rustfmtRuns`
- `LookPath` fails: one skip over all files, old note text. Correct.
- Two editions: program set on each run by index, so the writes stick. Correct.

`runTool`
- All files skipped: "no python file was formatted". Correct.
- 1 of 2 skipped: "1 of 2 python files were not formatted", and the other run still goes ahead. Correct.
- Two different skip reasons: two notes, each with its own count. Correct.
- One run fails: its note is added and later runs continue. Correct.
- Argument order for dotnet, node and rustfmt: the same as at the base. Correct.

`isDirectory`
- Missing path, file, symlink to a directory: false, false, true. Correct.

**Findings**

1. **MEDIUM, design**, `internal/sourceformat/ruff.go:76` and `:83`: a root `.venv` without ruff blocks the PATH fallback for a nested project whose own `.venv` is missing.
   - **Cause:** the loop visits the root even when it holds no `pyproject.toml` (line 71), and line 76 then sets `hasVenv` from the root's `.venv`. Line 83 returns the skip before `LookPath` at line 86.
   - **Input:** `a/pyproject.toml`, no `a/.venv`, a root `.venv` holding only pytest, ruff on PATH. `a/x.py` stays unformatted with `a/.venv/bin/ruff is absent`.
   - **Against the task:** its Expected section wants a fallback when "A project's `.venv` may be missing in a fresh worktree". Here that project's `.venv` is missing, and an unrelated environment turns the fallback off.
   - **Note:** the docs describe this behaviour ("a project with no `.venv` beside any of those"), so a fix changes `internal/sourceformat/doc.go:14`, `docs/languages.md:196` and the `ruffOf` comment too. One narrow fix is to count the root's `.venv` only when the root holds a `pyproject.toml`.

Tool calls: none. No throwaway repository created.
