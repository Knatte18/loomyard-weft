# Add a python scoper, one scoper table and .py to the shell guard

`gate.scoper: python` now validates.
Under it, a computed or `--base` scope narrows a tier to the pytest test files the diff's imports reach.
A diff the derivation cannot judge runs the tier whole, with the reason on stderr.
A shell edit of a `.py` file is refused, as one of a `.go` or `.cs` file already is.

## Scoper table

Every site that branched on a scoper name now reads one row of a table in `internal/gateslot/scoper.go`.
The rows are `go`, `none`, `dotnet` and `python`; the validation message lists the table's names.
A row holds:
- the scope derivation and the red-first mode;
- whether red-first runs the shared build;
- the farm language and the build-cache trim;
- whether the scoper takes Go's extras (guard step, `//lym:only` targets, carry-over, tmux prebuild);
- how `own` and `card` scopes map.

The readers moved to the table are `gatecli` (`scope.go`, `tiers.go`, `run.go`, `only.go`, `green.go`, `farmroute.go`),
`buildcache`'s trim map and `beamcli`'s dobbyprime skip.
The `go`, `none` and `dotnet` rows keep their old behavior.

The python row takes none of Go's extras, as the dotnet row.
Scope `own` runs as `diff`, as under dotnet.
Scope `card` runs as `diff` and says so on stderr, since no plan-card derivation exists for Python yet.
Red-first is unsupported (as under `none`) and the row names no farm language.
So a python hub's red-first check passes with its "cannot judge" exit, and every tier run stays on this machine.
`farmBar` now names a missing farm language as the reason a run stays local.

## Python impact derivation

`internal/pythonimpact` is new.
It reads Python source with its own lexer and runs no interpreter or pytest configuration read.

- The lexer reads every `import a.b` and `from a.b import c` anywhere in a file, including functions, `try` and `if TYPE_CHECKING` blocks.
  It also reads the string items of a `pytest_plugins` assignment.
  It skips comments and every string literal, follows continuations and parenthesized lists, and resolves relative imports against the importing file.
- A module `a.b.c` names every file whose worktree-relative path ends in `a/b/c.py` or `a/b/c/__init__.py`, and the same for its parents.
  `from a.b import c` also names `a.b.c`.
  Suffix matching needs no source-root rule and holds for src and flat layouts.
  The paths matched include the `.py` paths the diff deletes or renames away, so a file that still imports a removed module is selected.
- The closure starts at the changed `.py` files and adds every importer until nothing changes.
  A test file (`test_*.py` or `*_test.py`) in the closure is selected;
  a `conftest.py` in it selects every test file in its directory and below.
- Tool output (`.venv`, `__pycache__`, `.pytest_cache`, a directory holding `pyvenv.cfg`, `.pyc` files) leaves the diff and the scan.
  `gate.inert_paths` paths are inert; a diff of inert paths alone is the empty scope, and a non-empty diff selecting no test file is "no test file".
- The scope is Whole, with a reason, when the base is empty or not an ancestor of HEAD, when a changed path is neither inert nor `.py`
  (`pyproject.toml`, `uv.lock`, `pytest.ini`, data files), when a changed `.py` file lies outside the tier's `dir`, or when a git read, the scan or a source read fails.
- A narrowed tier runs its command once, with `{targets}` as the selected files relative to the tier's `dir`; a Whole run renders `all_targets`.

The closure misses a module named only in a computed string (`importlib.import_module`, `__import__`), a plugin entry point,
a file a test reads by path, and a test file outside pytest's default names.
Two source roots holding a module of one dotted name both match, which costs time and misses no test.

## Shell guard

`py` joins `sourceFilePattern` in `internal/shellguard/rows.go`, so `sed -i`, a heredoc or a redirect into a `.py` file is refused.

## To check by hand

- `internal/pythonimpact/narrow.go`, `newModuleIndex`: absolute imports match by worktree-relative path.
  Try a tier whose `dir` is a package and whose tests import it by its full dotted name, such as `from app.flat.calc import f` under `dir: app`,
  and confirm a change to the module selects those tests.
- Nothing here ran pytest or `uv` against a real project; the derivation is pinned by fixture trees only.

## Merge danger

**Door:** two-way
**Blast radius:** gate
