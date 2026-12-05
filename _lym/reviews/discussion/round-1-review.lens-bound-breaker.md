```yaml
lens: bound-breaker
outcome: reported
```

Lens: bound-breaker. I attacked every bound, guard and claim the decision record states for the python-support task.

**Claims attacked**

- D3, a collection error counts as a failure: held. JunitXML records it as an `error` with "collection failure" (`_pytest/junitxml.py:210`). The run exits 2, so the tier fails anyway.
- D3, exit 5 means no tests were collected: held (`_pytest/main.py:388-389`).
- D3 Bound, the gate's `--junit-xml` beats one in `addopts`: held, since pytest places `addopts` before the command-line words.
- D3, the farm's rerun cause reads a pass: broken. On the farm the JUnit file is never read (F4).
- D4, an import error in a named test's file counts as red, while exit 2, 3 or 4 is neither: broken, because pytest's collection error itself exits 2 (F1).
- D4, which changed files keep the head's text: broken (F2, F3).
- D4 Bound, a new source module only tests import: broken. The rule never tells new from changed, so a fixed module gets the head's text too (F2).
- D4, a changed `conftest.py` keeps the head's text: broken. A conftest import error exits 4 with no XML (F5).
- D4, every named node id is found on the base: held, since the checkout keeps the head's test text.
- D2 closure from the changed files: broken for a deleted or renamed module (F6).
- D2, the suffix rule over-selects and never misses a test: held for name collisions.
- D2, an inert-only diff gives the empty scope: undefined, since "inert" is never defined (F10).
- D5, a kept farm build's `.venv` runs from any directory: unpinned, with a toolchain-change path left open (F8).
- D6, resolving `uv python find` to the managed install: unpinned (F7).
- D6, the programs `python3` and `uv`: the seam returns one program per language (F11).
- D7, the keep-local rule leaves ordinary locks able to farm: broken (F9).
- D7, the documented build installs offline from the lock's export: unpinned, `uv export` emits the project by default (F12).
- D7 glibc bound: held as stated.
- D10, the shell guard's source list lacks `py`: held (`internal/shellguard/rows.go:311`).
- Constraint on the architecture shared by the hub and its farm: held.
- Constraint that `shuttle.deny_python` matches only in command position: held as far as context shows.

**Findings**

**F1. BLOCKING, design.** Location: decision-record.md D4, its bullets on lines 104 and 106, and the acceptance criterion on line 246.
- With default options, any collection error, including an import error in a named test's file, makes pytest exit 2.
- So the most common Python red-first case can never count red: a test that imports a name the fix adds hits D4's "exit 2 … is neither red nor green" rule instead. The criterion "a test whose file fails to import on the base counts red" cannot pass as written.
- Evidence: `_pytest/main.py:394-401` raises `session.Interrupted("N errors during collection")` unless `--continue-on-collection-errors` is set. `_pytest/main.py:336-345` maps that to `ExitCode.INTERRUPTED` (2). The pytest source read is `/home/knatte/.cache/uv/archive-v0/3vXJRY5_u0hfDDbj/_pytest/`, pytest 9.1.1.
- Fix: the gate adds `--continue-on-collection-errors` in red-first, which makes it exit 1, or judges the XML before the exit code. Record the observed exit code.

**F2. BLOCKING, design.** Location: D4 line 97, the kept-files rule, against the D4 Bound on line 110.
- Counterexample: library module `pkg/ops.py` is imported in-tree only by `tests/test_ops.py`, and a bug run fixes it there.
- `ops.py` is then "a changed `.py` file that only test files … import". The checkout keeps the head's text, so the fix runs on the base, the test passes, and red-first refuses a real bug fix.
- The bound claims this hits only a *new* source module, but the rule cannot tell a helper from a source module by importers alone. The D4 acceptance criterion on line 245 ("a changed source module is not [kept]") contradicts the rule.

**F3. BLOCKING, design.** Location: D4 lines 96-97.
- The checkout keeps only `.py` files, while dotnet keeps every changed file of the test project (`internal/gatecli/redfirstdotnet.go:228-256`).
- Counterexample: a bug run adds `tests/data/case.json` and a test that reads it. On the base the file is missing, so the test fails with `FileNotFoundError` and counts red without exercising the bug. That is a false red, and the guard passes.
- A run that changes `pyproject.toml`'s `pythonpath`, `markers` under `--strict-markers`, or `testpaths` runs under the base's settings, so it collects wrongly or errors.
- No bound states either case.

**F4. BLOCKING, design.** Location: D3 line 80 and lines 84-85, against D6 and D7.
- A pytest tier must set `results: junit`, so its counts exist only in the XML file the run writes.
- Today `farmBar` keeps a results-file tier local because "the farm would keep" the file (`internal/gatecli/farmroute.go:180-181`).
- The record never says how the JUnit file returns from a farm run. Either every pytest tier is barred from the farm, which makes D6 and D7 dead, or a farm run reads no XML and fails as "no XML file". D3's claim that the farm's rerun cause reads a pass cannot hold.

**F5. MEDIUM, design.** Location: D4 line 97 (a changed `conftest.py` keeps the head's text) and line 106.
- If the head's `conftest.py` imports a name only the head defines, pytest fails before configuring. It returns `USAGE_ERROR` (4) and writes no XML, so red-first fails instead of counting red.
- No bound names this.
- Evidence: `_pytest/config/__init__.py:224-226` (`ConftestImportFailure` → `ExitCode.USAGE_ERROR`).

**F6. MEDIUM, design.** Location: D2 lines 55-59 and the Bound on line 72.
- Counterexample: delete or rename `pkg/util.py` while unchanged `pkg/a.py` still imports it.
- The head's scan holds no file whose path ends in `pkg/util.py`, so no importer is linked to the changed path. `tests/test_a.py` is not selected: the diff is NoTestFile or narrowed without it, and a broken import passes the narrowed gate.
- The Bound lists computed imports and plugins but not deleted or renamed modules.

**F7. MEDIUM, design (unpinned tool fact).** Location: D6 line 130.
- That `uv python find` in a worktree with `.venv` prints `.venv/bin/python`, and that it resolves through symlinks to a directory below `uv python dir`, is stated without an observed result or pin.
- uv's minor-version link directories make the resolved path's shape uncertain.
- I could not observe it: no uv venv or managed Python exists on this machine.

**F8. MEDIUM, design (unpinned).** Location: D5 line 120 ("a kept farm build's `.venv` runs from any directory").
- A run copies a kept build out of the store (`internal/farmserve/buildstore.go:26`).
- The `.venv`'s `bin/python` link and its `pyvenv.cfg` `home` name the farm toolchain's absolute path, and toolchains sit in version-named directories under `internal/lymdirs/dirs.go:298`.
- The record does not say whether the build key changes with the toolchain. If it doesn't, a kept `.venv` points at a provisioned version that may be gone, and nothing pins that a copied venv still runs.

**F9. BLOCKING, design.** Location: D7 lines 145-155.
- `uv.lock` is universal, and the record never says how it treats packages limited to other platforms.
- Counterexample one: a Windows-only dependency such as `pywin32; sys_platform == 'win32'` has only Windows wheels. It counts as "a package with no sendable wheel", so every Python run of that hub stays local.
- Counterexample two: a sdist-only package keeps the hub local the same way.
- Counterexample three: one name locked at several versions under fork markers, such as `numpy` for `python&lt;3.10` and `&gt;=3.10`. The other branch's version has no wheel for the toolchain's `cpXY`.
- So ordinary locks cannot farm. Packages whose markers exclude the farm's platform or Python should be skipped, not counted unsendable.

**F10. LOW, consistency.** Location: D2 lines 64 and 66.
- "Inert" is used but never defined. It could mean `gate.inert_paths` (`internal/gateslot/config.go:67-68`, today used only under the none scoper), `docs/`, or the dropped tool-output paths.
- So which diffs give the empty scope and which run Whole is undefined.

**F11. LOW, design.** Location: D6 line 128.
- "Programs on a run's PATH are `python3` and `uv`", but `Language.Program()` returns one string per language (`internal/farmwire/dependency.go`).
- `farmPrograms` and `failOnCarriedToolSkips` (`internal/gatecli/farmroute.go:441-470`) read that single program, so a test skipped for a missing `uv` is not caught as a lost toolchain.

**F12. MEDIUM, design (unpinned).** Location: D7 line 152 and D5 line 118.
- `uv export` emits the project itself (`-e .`) unless told not to. The documented build does not name `--no-emit-project`, nor pin the offline result of the export-then-`uv pip install` sequence.
- An emitted project needs a build backend offline, which D5's own rationale says the farm cannot install.

**Tool calls**

1. Located pytest's source on disk and grepped its exit-code paths. My context held no pytest source, and I may not run Python.
2. Read `_pytest/main.py` and `_pytest/config/__init__.py` around collection-error, not-found and conftest-failure exits, to confirm F1 and F5.
3. Searched for a uv-created `.venv` and managed Python to observe `bin/python` links. None exists, so F7 and F8 stay unpinned.
4. Grepped farmserve for how kept builds and toolchain directories are keyed. My context lacked the farm server side.
5. Read `toolchainDir` and `FarmToolchainDirName` to see how toolchain paths are named.
6. Grepped gatecli `farmattempt.go` for the build key's inputs. It did not show whether the toolchain version is among them, so F8 stays open.

I created no throwaway repositories.
