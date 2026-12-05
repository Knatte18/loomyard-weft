```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: ran each decision's mechanism end to end on one concrete case and checked the end state against the decision's purpose.

**Decisions walked**
- D1, case `lym gate test --gate card` on a python hub: the row sends card scope to diff, and `farmLanguage` reads the row and gets python. Purpose met.
- D2, case a rename of `pkg/old.py` to `pkg/new.py` while an untouched `tests/test_x.py` still imports `pkg.old`: no test is selected. Purpose not met (finding 4).
- D2, case a diff that changes only `README.md`: the step's input "inert" is never defined. Purpose undetermined (finding 7).
- D3, case a local tier with an ImportError at collection: exit 2, an error testcase in the XML, the tier fails. Purpose met.
- D3 with D6 and D7, case the same pytest tier placed on the farm: the XML file is never on this machine. Purpose not met (finding 2).
- D4, case a bug test `test_divide_by_zero` that imports a `safe_divide` added on head: two of its bullets give opposite verdicts. Purpose not met (finding 1).
- D4, case a changed `conftest.py` that imports a symbol new on head: exit 4 with no XML, so red-first fails instead of counting red. Purpose not met (finding 5).
- D4, case a new `tests/data/case.json` the changed test reads: false red. Purpose not met (finding 3).
- D5, case a local `gate.build` of `uv venv` plus an export install with no project, then a tier run of `.venv/bin/python -m pytest`: base or head code imports through `pythonpath`. Purpose met.
- D6, case a task worktree with a uv-built `.venv` while the prime anchor has none: the toolchain is resolved somewhere other than the worktree. Purpose not met (finding 6).
- D6, case a system Python: the existing listener sends runs with no toolchain instead of keeping them local. Purpose not met (finding 6).
- D7, case a lock holding `cryptography` with only `cp39-abi3-manylinux…` Linux wheels, on a cp312 toolchain: run kept local. Purpose not met (finding 8).
- D7, case a lock holding `pywin32`, Windows-only by marker: run kept local. Purpose not met (finding 9).
- D8, doc case: purpose met.
- D9, case card scope after quarry lands: seeds go into D2's closure. Purpose met.
- D10, case `sed -i … foo.py`: refused once `py` joins `sourceFilePattern`. Purpose met.

**Findings**

1. **BLOCKING · design · decision-record.md D4 bullets 1 and 3.** For a Python bug test that imports a symbol new on head, D4 calls the run both red and a failure.
   - In the base checkout, `from calc import safe_divide` fails at collection. pytest then exits 2 ("Interrupted: 1 error during collection") and writes an error testcase to the XML.
   - Bullet 1 counts that as red, while bullet 3 makes exit 2 "neither red nor green" and fails red-first. This is the most common Python red-first case, and the record says neither which bullet wins nor whether the gate passes `--continue-on-collection-errors`, which would make the exit 1.
   - Exit code 2 for a collection error is pytest's own behaviour and is not pinned in Constraints (decision-record.md:104-106, :213).

2. **BLOCKING · design · decision-record.md D3 together with D6 and D7.** A pytest tier needs `results: junit`, but on a farm run the gate's XML file never reaches this machine.
   - The results file goes in a `lymtemp` directory on this machine, and the gate reads it there after the command ends (internal/gatecli/tierrun.go:807-839).
   - A farm run writes it on the farm. `farmBar` keeps a vstest tier with a results file local for exactly this reason (internal/gatecli/farmroute.go:180-181), but it has no pytest case.
   - So a pytest tier sent to the farm fails as "no XML file", or, if it is barred, D6 and D7 never run a Python tier. No decision says how the XML comes back from the farm.

3. **MEDIUM · design · decision-record.md D4 line 97.** The checkout keeps only `.py` files, so a test that reads new non-`.py` data fails on the base for the wrong reason and counts red.
   - Case: a test reads a new `tests/data/case.json`, which the base checkout lacks. It fails with FileNotFoundError, which counts red, and red-first passes without showing the bug.
   - The dotnet path keeps every changed file of the test project (internal/gatecli/redfirstdotnet.go:228-260).
   - The same gap applies to a run that first adds `pythonpath` to `pyproject.toml`. No bound states either case.

4. **MEDIUM · design · decision-record.md D2 lines 55-59.** A deleted or renamed module selects no importer.
   - Suffix resolution runs against the head's scan, which no longer holds `pkg/old.py`. An untouched `tests/test_x.py` that still imports `pkg.old` is therefore not linked, and the diff is NoTestFile.
   - The broken test runs only at the landing gates.
   - The Bound (line 72) lists computed imports, plugins, by-path reads and non-default names, but not this case.

5. **MEDIUM · design · decision-record.md D4 lines 97 and 104-106.** A changed `conftest.py` that imports a symbol new on head makes red-first fail rather than count red.
   - pytest reports a conftest import failure as a usage error, exit 4, before the JUnit plugin writes any file.
   - D4 keeps the head's conftest, so the run hits bullet 3. That fails red-first on exactly the kind of fixture a bug test adds, and no bound names it.

6. **MEDIUM · design · decision-record.md D6 lines 130 and 137.** D6 resolves the toolchain "in the worktree", but the listener resolves it once at its start, in the anchor path.
   - The listener calls `farmlisten.CallerToolchain(ctx, language, location.AnchorPath())` (internal/gatecli/farm.go:140).
   - A prime anchor with no `.venv` makes `uv python find` print a system Python. In that case:
     - a task worktree's uv-managed interpreter is never sent;
     - on that error the listener falls back to `Toolchain{Language}` with no version, so the runs use the farm's own Python (farm.go:141-144) instead of D6's "stay on this machine".
   - No decision names the bar that keeps them local.

7. **LOW · consistency · decision-record.md D2 lines 64 and 66.** "Inert" is the input to the empty-scope and Whole rules but is never defined.
   - It could mean `gate.inert_paths` (internal/gateslot/config.go:67), which today is read only by the none scoper, or `docs/`, or the dropped tool output.
   - Depending on which, a docs-only diff is empty scope or Whole.

8. **MEDIUM · design · decision-record.md D7 line 151.** `abi3` is an ABI tag, not a Python tag, so the stated filter drops common abi3 wheels.
   - A wheel such as `cryptography-…-cp39-abi3-manylinux_2_28_x86_64.whl` has Python tag `cp39`. That is neither generic nor the toolchain's `cp312`, so the filter as written rejects it.
   - The package then has no sendable wheel and the run stays local.
   - The filter should accept ABI `abi3` with a `cpN` at or below the toolchain's version.

9. **MEDIUM · design · decision-record.md D7 lines 145 and 154-155.** Platform-only lock entries keep ordinary locks off the farm.
   - A registry package locked only for another platform, such as `pywin32` under `sys_platform == 'win32'`, has no Linux wheel, so the lock "names a package with no sendable wheel" and every Python run stays local.
   - The lock's export would not install that package on Linux anyway.
   - An sdist-only package does the same.
   - The keep-local rule does not distinguish a package the farm's install would need from one it would skip.

Tool calls: 1 — `internal/gatecli/tierrun.go:790-860` (`runCommandStep` and the results directory), to see where a results file is written and read, which the manifest did not show.

No throwaway repositories were created.
