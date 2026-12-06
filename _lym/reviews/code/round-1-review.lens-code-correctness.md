```yaml
lens: code-correctness
outcome: reported
```

I reviewed the diff for code correctness: for each function and branch the diff adds or changes, I ran one concrete input through it step by step. I found one MEDIUM defect and three LOW ones.

## Cases run

- **`ChangedTests`** (`internal/pythonimpact/changedtests.go:54`):
  - A missing head file is passed over. A file the base lacks marks every head test changed. A read error is named. Correct.
  - Renamed, moved into a class, or moved to another file reads as changed; a deleted test is passed over. Correct.
  - A function defined twice: in both trees the last definition counts. Correct.
- **`testDefinitions`** (`changedtests.go:113`):
  - Decorator, then def; `async def`; a nested `Test*` class; a function inside a function, which is skipped. Correct.
  - A test under `if True:` is read as module level, as pytest collects it. A comment or blank line inside a body changes nothing. Correct.
  - A decorator on a test class: the decorator is reset at the `class` line, so changing it changes no test. This is a defect (finding 3).
- **`tokenize`**: the token offsets match the BOM-trimmed source, and the number text is kept. String tokens carry their body, so an edited string literal does count as a change. Correct.
- **`pythonRedFirstCall.run`**:
  - A diff with no changed test, a key with no junit tier, and a failed export all exit before anything is made or linked. Correct.
  - When `keepHeadTestSide` fails, no link exists yet. When `linkVirtualEnvironments` fails partway, the links made so far are removed by the deferred call. Correct.
  - Defers run in the order `stop`, `removeLinks`, then `os.RemoveAll(dir)`. On a signal, the early return also runs them. Correct.
  - Several tiers: one red tier gives exit 0. "No test ran" in one tier plus green in another gives green. An unjudged tier with no red gives exit 1. Correct.
  - Some changed tests ran and passed while others ran in no tier: the result is green. Defect (finding 1).
- **`judgePythonRedFirst`**:
  - An unreadable file is unjudged. A file with no test case means no test ran, whatever the exit code. Defect (finding 2).
  - Red, from a failure or a collection error, wins over the exit code. Exit 0 is green. Correct.
- **`junitNamesTest`**: tried a rootdir at the checkout root, at the tier dir, and at the tests dir; a parametrized id; a collection error with an empty classname; a same-named class in another module. Correct.
- **`linkVirtualEnvironments`**: tier dir empty gives `"."` and is de-duplicated. An absolute dir is skipped. A directory without `.venv` is skipped. A name already present in the checkout is skipped. Correct.
- **`keepHeadTestSide`**, **`isTestSide`**, **`keepWorkingTreeText`**: a deleted test-side file is removed from the checkout, and a data file under `tests/` is kept. The dotnet refactor keeps the same semantics. Correct.
- **`derivePythonScope` / `pythonScope` with `--card`**: a Go plan falls back to whole with a message. No seeds gives an empty share, the same as dotnet. Seeds are derived per tier directory. Correct.
- **`DeriveCards`**: empty, inert, non-`.py`, outside-dir and unknown-module seeds; a module that resolves through `bySuffix`; an absent file seed. Correct.
- **`CardPythonSeeds` / `pythonSeed`**:
  - Path, file self glyph, member glyph, module self glyph, handle, directory: correct.
  - A repo-root file such as `setup.py` is canonicalised to a slash-free glyph and read as module `setup.py`, which falls back to whole. Defect (finding 4).
- **`ParseRef`**: switching from `lang != CSharp` to `lang == Go` leaves Go and C# unchanged. Under Python, a path self glyph falls back to Go. Correct.
- **`Row.IsTestFile`**: the `test_` prefix applies only to `.py` files; `tests/conftest.py` counts through the dir suffix; `test_data.json` does not count. Correct.
- **`tiers.go`**: the `junitFile` passthrough works. `finish` keeps a file the caller names, because `dir` is empty and `discard` does nothing. Correct.

## Findings

1. **MEDIUM | design** | `internal/gatecli/redfirstpython.go:271-277` (`judgePythonRedFirst`) and the `ran` flag in `run` at `redfirstpython.go:140-147`.
   - **Problem:** a green verdict never checks that each changed test appears in the JUnit file. Example: `pytest -m "not slow" {targets}` with two changed tests, A (marked slow, fails on the base) and B (passes). The tier runs only B and exits 0, so the call exits `RedFirstGreenExit` and says every test passed on the base, though A never ran in any tier.
   - **Impact:** a real fix is refused with "does not show the bug".
   - **Evidence:** `redfirstpython.go:262-277`, where `discovered &gt; 0` and `exitCode == 0` with no red tests give green; and `run`, which sets `ran = true` for any such tier.
2. **LOW | design** | `internal/gatecli/redfirstpython.go:259-260`.
   - **Problem:** `discovered == 0` sets `noTestRan` whatever the exit code. pytest exit 4 (a node id not found, e.g. a `Test*` class with `__init__` that `ChangedTests` still names) or exit 3 (internal error) writes an empty JUnit file. The call then reports "the run of tierN ran none of them", which suggests markers deselected the tests, and exits with the code a red-first gate passes.
   - **Comparison:** dotnet's `noTestRanReason` (`redfirstdotnet.go:162-167`) names the exit code; this path drops it.
   - **Evidence:** `redfirstpython.go:259-260`, `redfirstpython.go:136-137`.
3. **LOW | design** | `internal/pythonimpact/changedtests.go:156-158`.
   - **Problem:** a decorator on a test class is dropped. The `class` branch resets `decorators`, and the class block keeps no tokens, so changing `@pytest.mark.parametrize(...)` on `class TestCalc:` changes none of its tests.
   - **Impact:** red-first exits `RedFirstNoTestExit` for a diff whose only test change is that decorator. The scope asks for definitions "with decorators", which covers function decorators only.
   - **Evidence:** `changedtests.go:136-160`.
4. **LOW | design** | `internal/planparser/pythonseed.go:162-179`, through `RefFile`/`refUnit` (`targetdirs.go:384-399`).
   - **Problem:** a repo-root Python file target such as `setup.py` is canonicalised to a slash-free glyph `setup.py#`. The Python alphabet parses that as module `setup.py`, so `RefFile` returns false and the seed becomes Module `setup.py`. `DeriveCards` then finds no file for `setup/py` and the whole tier falls back to whole.
   - **Impact:** a safe over-run, not a wrong narrowing. `planparser/doc.go` documents that such a root file has no disk path.
   - **Evidence:** `targetdirs.go:392-398`, `normalize.go:124-130`, `derive.go:103-107`.

No throwaway repositories were created.

Tool calls:
1. Read `hasFileExtension` (`planparser/normalize.go`), `refUnit` (`targetdirs.go`) and `dotnetScope`'s card branch (`dotnetscope.go`). My context lacked them, and I needed them to trace `pythonSeed`/`RefFile` on Python glyphs and to compare the `--card` path with dotnet's.
