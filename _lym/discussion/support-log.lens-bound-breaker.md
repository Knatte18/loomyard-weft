```yaml
lens: bound-breaker
outcome: reported
```

Lens: bound-breaker. I tested each bound, guarantee and claim about existing code in the decision record against concrete counterexamples.

**Findings**

1. **BLOCKING — D7/D8: offline build of the project itself has no build backend.**
   - D7 sends only the registry packages `uv.lock` names.
   - The project's own package is no dependency. Its `[build-system]` requirements, such as hatchling or setuptools, are not locked packages, so they never travel.
   - On the farm the documented `gate.build` installs the project, either as `-e .` or as `uv export`'s default project line. That install needs the build backend under build isolation, which `UV_OFFLINE` and the wheel directory cannot supply.
   - Counterexample: a src-layout project with `build-backend = "hatchling.build"` fails its farm build every time, while the same build passes on the hub machine.
   - The record neither sends build-system requirements nor documents a build without installing the project, for example pytest `pythonpath` with `--no-emit-project` and no editable install.

2. **MEDIUM — D6: `uv python find` in a worktree with a `.venv` returns the venv's interpreter.**
   - D6 says the toolchain travels only when "that interpreter lies under the directory `uv python dir` prints".
   - uv's discovery prefers the project's `.venv` (`--system` exists to skip it), and D5 makes a `.venv` in every worktree.
   - So the path found is `<worktree>/.venv/bin/python3`. That is never under `uv python dir`, and the toolchain is never sent.
   - Counterexample: every documented Python hub. The fix is to resolve the venv's symlink or `pyvenv.cfg` `home` before the check, or to pass `--system`.

3. **MEDIUM — D6: uv's binary does not fit the seam's single distribution root.**
   - `hubLanguage.callerToolchain` returns one distribution root, and `keepsDistributionEntry` filters entries below that root.
   - The caller's `uv` usually lies elsewhere, such as `~/.local/bin/uv`, outside the CPython install directory.
   - "Travels inside the same distribution" therefore needs a file grafted from outside the root, which the seam has no way to express.
   - D6 states the result without the mechanism or its bound.

4. **MEDIUM — D4 with D3: red-first under marker-filtered tiers.**
   - D8 has tiers choose tests "by pytest markers in its command", for example `-m "not slow"`.
   - Red-first renders node ids into `{targets}`, but the command's `-m` still deselects a changed test of an excluded marker.
   - pytest then exits 5, which D3 counts as a zero-test pass. Red-first sees no red, so a correct bug fix whose test is marked `slow` fails the gate.
   - dotnet avoids this because a `--filter` after `--` replaces the tier's filter. The record has no equivalent and no stated bound.

5. **MEDIUM — D4: the checkout keeps only the changed test files.**
   - A new test often imports a new helper the same diff adds, such as `tests/helpers.py`, `tests/factories.py` or a fixture in `conftest.py`. None of these is a `test_*.py` file, so none is kept.
   - On the base the test's file fails to import. D4 counts an import error as red, so red-first passes whether or not the bug exists.
   - Counterexample: a test that would pass on the base, but whose diff also adds `tests/helpers.py`, is judged red. That is a false proof.
   - dotnet keeps every changed file of the test project, not only the test classes.

6. **MEDIUM — D7: the wheel filter ignores glibc and musl level.**
   - The filter keeps any Linux tag for the hub's architecture. The stated bound covers architecture only.
   - Counterexample: a `manylinux_2_39` wheel sent to a farm on glibc 2.35. Offline, uv finds no installable wheel, so the farm build fails instead of the run staying local, as D7 promises for unsendable locks.

7. **LOW — D3: an exit code with no XML file.**
   - pytest exit 4 (usage error, `conftest.py` import failure, a node id not found) and exit 3 (internal error) may write no JUnit file.
   - D3 covers "non-zero exit with no failure in the XML" but not a missing or partial XML.
   - D4 also passes node ids explicitly. A `def test_x` in a class not named `Test*` is not collected, so pytest reports it "not found" with exit 4, and red-first's judgement of that case is unstated.

8. **LOW — D3: other spellings of the JUnit option.**
   - D3 refuses only `--junit-xml` and `--junitxml` among the call's own words.
   - `-o junit_family=…` and `addopts = --junitxml=…` in `pyproject.toml` are not covered. `addopts` is prepended, so the gate's option, which comes later, wins.
   - So the guard holds against the hub's config, but the record does not say why.

9. **LOW — D6: `UV_PYTHON` with no toolchain sent.**
   - D6 sets `UV_PYTHON` to "the toolchain's interpreter" in a run's settings.
   - When no toolchain is sent (the system-Python fallback), that path does not exist on the farm, and uv commands fail rather than use the farm's own `python3`.
   - The setting must be omitted in that case, and the record does not say so.

10. **LOW — D2: the skipped directories.**
    - Skipping every `build` and `dist` directory drops real source in a repository whose package is named `build`, or that has a `dist/` source package.
    - The closure then misses importers there, which contradicts "costs time and never misses a test" for these cases.
    - A changed `.py` file under a skipped directory is also unaddressed: it is neither in the scan nor named as a Whole reason.

11. **MEDIUM — Scope (an existing path the record misses): the shell guard's source-file list.**
    - `sourceFilePattern` in `internal/shellguard/rows.go` lists `go|mod|sum|md|ya?ml|toml|sh|ps1|cs|csproj|sln|props|targets`, with no `py`.
    - On a Python hub, an agent's heredoc or redirect into a `.py` file passes the shell-edit guard that Go and C# sources get.
    - This is a hard-coded language list of the kind `PATTERN-code-conventions` asks D1 and D9 to make into table rows. The record does not mention it.

**Claims attacked**

| Claim | Result |
|---|---|
| D1: `own` and `card` run as `diff` under python | held |
| D1: python takes none of Go's extras, like dotnet | held |
| D2: suffix matching only over-selects | held, apart from the skipped directories (finding 10) |
| D2: a `conftest.py` in the closure scopes the tests below it | held |
| D2: Whole reasons for non-`.py` files | held |
| D3: exit 5 counts as a zero-test pass | held as a rule; breaks red-first (finding 4) |
| D3: own `--junit-xml` words refused | held (finding 8) |
| D3: missing XML | gap (finding 7) |
| D4: checkout mode with head test files | broken (finding 5) |
| D4: node ids and parametrize | held, apart from uncollected classes (finding 7) |
| D6: toolchain only from a uv-managed install | broken (finding 2) |
| D6: uv inside the distribution | broken (finding 3) |
| D6: system-Python fallback | partial (finding 9) |
| D7: registry wheels by URL and hash | held |
| D7: unsendable locks keep runs local | broken for glibc level (finding 6) and for the project build (finding 1) |
| D7: tag filter | partial (finding 6) |
| Constraints: `shuttle.deny_python` does not refuse `lym gate test` | held; the guard matches only in command position, so `./internal/pythonimpact` passes |
| Constraints: hub and farm share an architecture | held, but it is not enough for wheels (finding 6) |

**Tool calls**
- Read `pythonCommandPattern` and `sourceFilePattern` in `internal/shellguard/rows.go`, to test whether the python guard would refuse `lym gate test ./internal/pythonimpact`. My context held only the subagent's summary of the guard, not its regex.
