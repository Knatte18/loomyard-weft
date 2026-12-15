```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals for F1, F2 and F3 as the fixer carried them out.

No list is required by the lens, and I found no BLOCKING or MEDIUM defect.

**F1 (wrap the subtest in `if runtime.GOOS != "windows"`)**
I found no case where this is wrong. The `runtime` import is still used. The older subtests that skip inside `t.Run` are untouched, as the review allowed.

**F2 (`hasVenv = hasVenv || isProject && isDirectory(...)`)**
I ran these cases through the loop in `ruffOf`:
- **Root `pyproject.toml` with a ruff-less `.venv`, and a nested project with no `.venv`:** `hasVenv` becomes true at the root, so the file is skipped with no PATH fallback. That matches the stated condition and the uv-workspace intent.
- **Root with no manifest and a ruff-less `.venv`, nested project with no `.venv`:** `hasVenv` stays false, so the file takes the PATH ruff. The new `.venv/pyvenv.cfg` row covers this, and I saw it fail before the change in the fixer's red-check.
- **Root with no manifest and a root `.venv` that holds ruff:** the `dir == "."` branch still returns the candidate, so root-ruff formatting is unchanged.
- **File at the root with no manifest:** `inProject` is false, so it is skipped. This is unchanged.
- **Existing row `AVenvWithoutRuff_AndAFileOutsideAnyProject_...`:** `a/.venv` sits beside a manifest, so `a/x.py` is still skipped and `top.py` is skipped as outside any project. The gate passed.

I found nothing else the proposal breaks.

**LOW: the changed `_lym/landing/summary.md` list item 3 runs past the 120-character prose line limit.**
- Text: "3. the ruff on PATH, for a file in a project when no `pyproject.toml` above it has a `.venv` beside it, such as in a fresh worktree."
- Evidence: the line is about 128 characters of text. `lym loom validate-description` and `lint-comments` do not check it, so nothing flagged it. The `prose` rule asks for a break before the "such as" clause. The same limit applies to the changed `- **PATH is used only ...**` bullet, which is about 98 characters and fine.

**F3 (comment rewrites)**
The new wording is accurate against `ruffRuns`, which makes one skip per reason. It also still covers in-process parse notes and failed-run notes. I found no issue.

**Throwaway repositories:** none created.

**Tool calls:** none. Everything I needed was in context.
