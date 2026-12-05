# A python scoper: one scoper table, pytest impact scope, .py shell guard

`gate.scoper` now accepts `python`.
Under it, a computed or `--base` scope narrows each tier to the pytest test files the diff's imports reach.
It falls back to a whole run, naming the reason, when it cannot narrow.
The shell guard now refuses a `sed -i`, heredoc or redirect into a `.py` file.

## One scoper table (`internal/gateslot/scoper.go`)

Every scoper-dependent choice used to be a branch on a scoper-name literal, spread over gateslot, gatecli, buildcache and beamcli.
It now lives in one table of `ScoperRow` values keyed by name, with rows `go`, `none`, `dotnet` and `python`, read through `LookupScoper` and `Config.ScoperRow`.
A row holds:

- the scope derivation (`ScopeGoPackages`, `ScopeDotnetProjects`, `ScopePythonTestFiles` or `ScopeWhole`);
- whether scope `own` and `--card` run as the diff scope;
- the red-first mode and whether red-first runs the shared build;
- the farm language;
- the build cache the upkeep trims;
- whether the scoper takes Go's extras: the guard step, `//lym:only`, the carry-over of a green package entry and the tmux tier.

Each former branch now reads a row field instead:
the red-first mode map, `NarrowingTrusted`'s source rule and the validation in gateslot;
`computeScope`, `tier0BaseScope`, `narrowDiffOnlyTiers`, the vet step, the `--guards` refusal, the guard scan, the tmux-tier refusal, `//lym:only`, the marked scope, the green record's package carry, `unrunProjectLines` and `farmLanguage` in gatecli;
the trim map in buildcache;
and the upkeep call in beamcli.
The validation message now lists the table's names: `want go, none, dotnet or python`.

The python row:

- narrows through `pythonimpact`;
- runs scope `own` as `diff`, as dotnet does;
- runs `--card` as the diff scope and prints a stderr line saying so, since it reads no plan cards yet;
- has red-first mode unsupported, so red-first exits `RedFirstUnjudgedExit` and the red-first gate passes;
- names no farm language, so `farmBar` keeps every tier run on this machine;
- takes none of Go's extras.

## Python impact derivation (`internal/pythonimpact`)

`DeriveDiff(ctx, worktree, dir, base, inert)` mirrors `dotnetimpact.DeriveDiff` and returns a `Scope` of the selected test files relative to the tier's `dir`, or `NoTestFile`, or Whole with a reason.

- The lexer (`Imports`) reads every `import` and `from … import` statement anywhere in a file, and the string items of `pytest_plugins`.
  It skips comments and all string literals, including those nested in f-string fields.
  It follows backslash continuations and bracketed lines, and resolves relative imports against the importing file's directory.
- A module `a.b.c` names every file whose path ends in `a/b/c.py` or `a/b/c/__init__.py`, and its parents do the same.
  `from a.b import c` also names `a.b.c`.
  Matching by path suffix needs no source root, and it holds for src and flat layouts.
  The matched paths include the changed `.py` paths that are gone from the working tree, so a test that still imports a deleted or renamed module is selected.
- The closure grows from the changed `.py` files through their importers.
  It selects the test files it reaches (`test_*.py`, `*_test.py`), and every test file below a `conftest.py` it reaches.
- Tool output is dropped from the diff and skipped by the scan:
  `.pyc` files, and paths under `.venv`, `__pycache__`, `.pytest_cache` or a directory holding `pyvenv.cfg`.
  Inert paths are dropped next, and an empty remainder is the empty scope.
  Any other non-`.py` path, such as `pyproject.toml` or `uv.lock`, and a `.py` file outside `dir` run whole.

In gatecli, the per-base, per-directory loop that `dotnetScope` held is now `diffScopeByDir`, shared by `dotnetScope` and the new `pythonScope`.
A narrowed python share runs the tier once in its `dir` with the selected files as `{targets}`.
The "selected no test class" line now takes its noun from the row, so a python hub reads "selected no test file".

## Design decisions

- `farmLanguage` still returns Go for a scoper name with no row.
  A loaded config always names a row, so only configs built in code without a scoper reach this branch, and existing tests build such configs.
  It keeps the old "Go under any other" answer for them.
- `RedFirstSharedBuild` is set on the dotnet row and pinned by the row test, but nothing reads it yet.
  The later python red-first work reads it to skip the shared build.
- Under the python scoper, `--card` ids are dropped before the plan is read.
  An unknown card id is therefore not refused there until the python card scope exists.
- `ScopeWhole` is the zero derivation, so a hand-built config with no scoper behaves as before: every scoped form runs whole.

## Tests

- `gateslot.TestScoperRows` (tier0) replaces `TestConfig_RedFirstMode` and pins every row field of all four rows; the red-first assertions move into it unchanged.
  The config load test gains `scoper: python`, and its unknown-scoper message names the four rows.
- `pythonimpact.TestDeriveChanges` (tier0, fixture trees on disk) covers the cases the derivation section above lists, including a deleted module, untracked `.venv`, `pyvenv.cfg` and `__pycache__` content, and the Whole fallbacks.
  `TestDeriveDiff` (tier1, real git) covers a changed module beside untracked tool output, a rename, a deletion, an empty base and a non-ancestor base.
- `shellguard.TestShellEditPattern_PythonSources` (tier0) matches the shell-edit pattern with Go's regexp: a redirect or heredoc into a `.py` file is refused, and a `.pyc` target is not.
  The grep-driven integration table gains the `.py` redirect row.

I ran no tests while writing this; the packages build and vet clean.

## Merge danger

**Door:** two-way
**Blast radius:** gate
