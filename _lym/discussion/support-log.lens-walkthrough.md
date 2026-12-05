```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: each decision run end to end on one concrete case, checking each step's input against what the step before it produces.

**Findings**

1. **BLOCKING — D4 with D5: red-first in the base checkout has no `.venv`.**
   - Case: a `bug` run under the documented setup. The tier command is `.venv/bin/python -m pytest {targets} {args}`.
   - Step 1: D4 exports the merge base into a fresh checkout.
   - Step 2: the tier runs with that checkout as its root. `redfirstdotnet.go` sets `run.checkoutRoot = checkout`, and dotnet's `dotnet test` builds there by itself.
   - Step 3: `.venv` is untracked and gitignored, so the export does not hold it. The command fails with "not found", the XML has no failure, and D3 fails the tier.
   - Outcome: nothing is judged, or a false red is counted. If the worktree's `.venv` were reused instead, its editable install points at the head's code, so the base would not be tested at all.
   - Gap: the record never says whether red-first runs `gate.build` in the checkout, or which interpreter and site-packages a checkout run uses. Either way D4's goal of "tests run on the base's code" fails for the setup D5 documents.

2. **BLOCKING — D7: the build backend is missing from the farm's wheel directory.**
   - Case: a src-layout project with `[build-system] requires = ["hatchling"]`.
   - Step 1: D7 names only the lock's registry packages. uv does not lock build-system requirements, so hatchling is not among them.
   - Step 2: the documented `gate.build` installs the project editable from the lock's export.
   - Step 3: on the farm, offline with find-links only, the editable install needs hatchling and cannot get it, so the build fails.
   - Outcome: the farm cannot run any project that installs itself. The acceptance test's "one small pure-Python wheel" lock may never reach this path.

3. **MEDIUM — D7: a dependency named by name and version cannot tell the farm which wheel files it holds.**
   - Steps: the hub sends `Dependency{Name, Version}`. The farm's `missingDependencies` calls `HeldFiles(dep)` to see what it has. D7 keeps wheels flat and "named by their wheel file names".
   - Gap: a wheel file name includes tags that cannot be derived from name and version. As stated, the held check cannot be computed.
   - What the record needs: a marker per name and version, or the file names carried in the dependency.

4. **MEDIUM — D6: `uv python find` returns the venv's interpreter, so the toolchain may never travel.**
   - Step 1: the hub resolves the toolchain in a worktree that, under D5, holds `.venv`.
   - Step 2: uv's discovery prefers the project's `.venv`, so `uv python find` prints `.venv/bin/python`.
   - Step 3: that path is not under `uv python dir`, so the check fails.
   - Outcome: a uv-managed CPython is never sent. The record does not say to resolve the symlink, or how to get from the interpreter's path to the install directory.

5. **MEDIUM — D4: the head's new fixtures are not kept, so a missing fixture counts as red.**
   - Case: a bug-fix test uses a new fixture added to `tests/conftest.py`.
   - Step: D4 keeps the head's text only for test files, by name. Dotnet's `keepHeadProjectFiles` instead keeps every changed file of the test project.
   - Outcome: on the base, the test errors with "fixture not found". The XML records that as an error, and D4 counts it red.
   - Effect: the gate passes without showing that the bug fails on the base.

6. **MEDIUM — D4: some node ids pytest cannot collect.**
   - Case 1: a `def test_x` inside a nested class. The id `<path>::<Class>::<name>` drops the outer class, so pytest cannot find it.
   - Case 2: a `def test_x` inside a class that is not named `Test*`, which pytest's default `python_classes` does not collect.
   - Either way pytest exits 4 (usage error) with no XML failure. D3 then fails the tier, and how red-first judges that is unspecified.

7. **LOW — D7 with D6: no Python version for the wheel filter without a sent toolchain.**
   - D7 keeps wheels tagged with the toolchain's own `cpXY`.
   - With a system Python, no toolchain is sent, so `cpXY` is unknown on the hub. The farm's own `python3` may also differ from the hub's.
   - The filter's input is undefined in that case.

8. **LOW — D2: string imports are missed.**
   - `pytest_plugins = ["pkg.fixtures"]` in a conftest is a string, not an import statement.
   - A change to `pkg/fixtures.py` selects no test, and the bound does not name this case.

**Decisions walked**

- **D1:** a run with `gate.scoper: python` and scope `own` or `card` maps to `diff`. Purpose met.
- **D2:** changed `src/pkg/util.py`, reached by `tests/test_core.py` through `pkg.core` (`from . import util`), with a conftest. Purpose met, apart from finding 8.
- **D3:** a failed test, a collection error and exit 5. Purpose met.
- **D4:** a new test that fails on the base. Purpose broken by findings 1, 5 and 6.
- **D5:** `.venv` made by `gate.build`. Met locally; it breaks D4 (finding 1).
- **D6:** a uv-managed 3.12 with `.venv` present. Purpose at risk (finding 4).
- **D7:** a lock with requests and hatchling. Purpose broken by findings 2 and 3.
- **D8:** docs only. Purpose met.
- **D9:** the card seeds of a glyph target. Purpose met, since it rests on quarry.

**Tool calls**

- Grepped `internal/gatecli/redfirstdotnet.go` for build and checkout handling: my context had only a summary, not where the checkout run executes or whether it builds.
