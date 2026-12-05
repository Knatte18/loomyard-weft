```yaml
lens: interactions
outcome: reported
```

Task: review how the record's decisions interact with each other, read-only, as the interactions lens.

**Findings**

1. **BLOCKING — D4 × D5 (red-first checkout and the per-worktree `.venv`).** Red-first may run the head's code while it claims to test the base.
   - D4 runs the named tests in an exported checkout of the merge base. D5 makes `.venv` once per worktree with `gate.build`, and the tiers run `.venv/bin/python -m pytest`.
   - The record never says which venv the checkout run uses. If it is the worktree's `.venv`, the project's editable install points at the worktree, so `import mypkg` loads the head's code. A real fix would then show green on the "base", and red-first would refuse every honest bug fix.
   - If the checkout gets its own build, it needs uv and maybe network, and the record does not say that either.
   - Evidence: D4 says "the run exports the merge base's tree"; D5 says "one virtual environment per worktree at `.venv`"; D8 says `gate.build` makes `.venv`.
   - Fix: D4 must state how the base checkout gets an environment whose project import resolves to the checkout, for example running the build in the checkout, or a non-editable or path-overridden install. Add an acceptance row that proves base code is what runs.

2. **BLOCKING — D5/D7 × the farm's kept build.** A later farm run can test stale code from an earlier run's directory.
   - D7 has the farm build make `.venv` with an editable install of the project. `docs/dotnet-hub.md` says a farm keeps a passing build's tree, later runs start from it and skip the build, and "output that records the tree's absolute path names that run's path."
   - A venv records absolute paths: the editable `.pth`, script shebangs and `pyvenv.cfg`. A later run that skips the build imports the project from the earlier run's directory, which holds stale code or is gone.
   - Evidence: the kept-build paragraph in `docs/dotnet-hub.md` against D5's `shared_build: true` and D7's documented `gate.build`.
   - Fix: decide whether Python tiers opt out of the kept build, or the venv is made relocatable or rebuilt per run. Add an acceptance case where two farm runs follow each other with changed source.

3. **MEDIUM — D6 × D7 (no toolchain sent, then the wheel filter).** When no toolchain is sent, the wheel filter has no Python version to filter on.
   - D7 keeps wheels whose Python tag is generic, `abi3` or "the toolchain's own `cpXY`". When D6 sends no toolchain, because the interpreter is a system Python, the run uses the farm server's own `python3`, whose version the hub does not know.
   - D6's `UV_PYTHON` is also undefined in that branch.
   - Evidence: D6 "Another interpreter … sends no toolchain"; D7's Python-tag filter.
   - Fix: in that branch, either keep the run local or state the filter's version source, and say what `UV_PYTHON` is.

4. **MEDIUM — D2 × D5/D8 (untracked build output in the diff).** Every diff can end up running Whole.
   - D2 reads the diff with untracked files included, like dotnet, and runs Whole on any changed path that is neither inert nor `.py`.
   - D5 and D8 create `.venv`, and pytest and Python write `__pycache__/*.pyc` and `.pytest_cache` into the tree. A D8 build that writes the lock's export file outside `.venv` adds another such file.
   - D2's scan skip covers the scan, not the diff. Unless those paths are gitignored, every diff after one run is Whole.
   - Evidence: D2's Whole rule; D2's skip list names "scan", not diff.
   - Fix: D2 drops those paths from the diff, or D8 states that `.venv`, `__pycache__` and `.pytest_cache` must be gitignored and that the export file stays under `.venv`.

5. **LOW — D3 × D4 (exit code 5 inside red-first).** D3 counts exit 5 as a zero-test pass. If D4's node ids collect nothing on the base, red-first reads that as green and fails. If a node id is not found, pytest exits 4, and the record does not say how red-first judges that.
   - Evidence: D3's exit-5 rule and its "any other non-zero exit with no failure in the XML fails the tier"; D4 counts only "a failed test, or a collection or import error" as red.
   - Fix: D4 states that zero tests collected, or exit 4, counts as unjudged or red, not as green.

6. **LOW — D2 × D4 (node-id path base).** D2 makes targets relative to the tier's `dir`. D4's `<path>::<Class>::<name>` does not say what `<path>` is relative to, and pytest resolves a node id against its working directory. State it.

**Pairs checked**

- D1 × D2: scope `own` and the pre-D9 card scope both run as diff. Held.
- D1 × D3: the counter belongs to the tier, not the scoper. Held.
- D1 × D4: the row's red-first mode is checkout. Held.
- D1 × D6: the row's farm language is python. Held.
- D1 × D9: the card fallback is replaced when D9 lands. Held.
- D2 × D4: the test-file rule and the changed-test names agree. Held.
- D2 × D5/D8: untracked `.venv`, `__pycache__` and export files in the diff. Broken (finding 4).
- D2 × D7: a `uv.lock` change runs Whole, and the farm sends the new dependencies. Held.
- D2 × D9: glyph-unit card seeds feed D2's suffix closure. Held.
- D3 × D4: a collection error counts red. Held. Exit 5 and exit 4 under red-first are unaddressed (finding 5).
- D3 × D5/D8: `results: junit` needs `{args}`, and the documented command has it. Held.
- D4 × D5: the base checkout against the worktree's editable venv. Broken (finding 1).
- D4 × D2 targets: the node-id path base is unstated (finding 6).
- D5/D7 × the farm kept build: venv absolute paths. Broken (finding 2).
- D6 × D7: no toolchain sent, then the wheel filter and `UV_PYTHON`. Broken (finding 3).
- D6 × D8: `python3` and uv on PATH, and the documented build. Held.
- Constraint deny_python × D5 and the tier1 tests: held.
- `PATTERN-gate-farm` × D7: the hub fetches, and the farm stays offline. Held.
- Acceptance coverage: every D1–D9 has a criterion. The red-first acceptance row does not prove base code runs (finding 1), and the farm acceptance row runs only one build, so it cannot catch finding 2.

**Tool calls:** none.
