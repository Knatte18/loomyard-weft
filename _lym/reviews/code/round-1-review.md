---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/pythonimpact/narrow.go#newModuleIndex
    summary: Suffix matching runs over tier-dir-relative paths, while D2 matches worktree-relative paths, so an absolute import whose dotted name starts at or above the tier dir names no file and its importers are dropped.
    fix: "In internal/pythonimpact, give narrow the tier dir (deriveChanges already holds it, cleaned to slash form) and pass it on to newModuleIndex. In newModuleIndex, key bySuffix by every trailing part of path.Join(dir, module) instead of module alone. Keep byPath keyed by the dir-relative module, since an anchored relative import resolves against the dir-relative file path. The indexed values stay the dir-relative file paths, so Scope.Files keeps its contract. Add one fixture to pyTree whose test imports the tier dir's own package by its dotted name, such as a test under app importing `app.flat.calc`. Make that a TestDeriveChanges row expecting the test selected."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/pythonimpact/lex.go#tokenize
    summary: A UTF-8 BOM at file start joins the first word, so an import on the first line is lost, and lone CR line endings emit no newline token, so only the first statement is read.
    fix: "In tokenize, skip a leading EF BB BF byte sequence before the loop. Treat a \\r not followed by \\n as a line end: emit the newline token when depth is 0, as the \\n case does. Keep CRLF as one line end."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/pythonimpact/lex.go#readPytestPlugins
    summary: "A string-valued pytest_plugins such as \"a.b, c.d\" becomes one module a/b, c/d that matches no file, though pytest splits a string value on commas."
    fix: "In readPytestPlugins, split each string token's body on \",\", trim each item, and append one Import per non-empty item with its dots replaced by slashes. Unverified: pytest's splitting of a str value in _get_plugin_specs_as_list was not read this session."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/farm.go:139
    summary: Under the python scoper farmLanguage returns an empty language, which the farm listener hands to farmlisten.CallerToolchain; that call fails, and the listener logs a misleading warning that this machine's toolchain is unknown.
    fix: "In the listener in internal/gatecli/farm.go, when farmLanguage(cfg.Scoper) is empty, skip the CallerToolchain call and its warning. Log once that the hub's scoper names no farm language, so the farm runs none of its tiers. Leave the rest of the listener as it is."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/scope.go:56
    summary: Shared gatecli comments still describe only the dotnet case although python now takes the same paths.
    fix: "Reword these comments to cover any scoper whose derivation selects tests: tierScope.noTests and scope.noTests (scope.go:56 and :70, \"the dotnet scoper found changes but no test class\"), the moduleTargets comments at scope.go:40 and :44 (\"the test project of a dotnet share\", where a python share holds test file paths), scope.go:182, which names only dotnetScope, and tiers.go:57 and :297 (\"selected no test class\")."
  - id: F6
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: The Blast radius line says gate, but the diff also changes the shell guard every agent's shell command passes through and the hub upkeep's build-cache trim.
    fix: "In _lym/landing/summary.md, under ## Merge danger, change the line to `**Blast radius:** hub`."
---

### [MEDIUM] Suffix matching uses tier-dir-relative paths, not worktree-relative ones

**Location:** `internal/pythonimpact/narrow.go#newModuleIndex`, fed by `scanTree` in `internal/pythonimpact/derive.go`.

**Issue:** D2 says an imported module `a.b.c` names every file whose *worktree-relative* path ends in `a/b/c.py` or `a/b/c/__init__.py`.
`scanTree` keys each file by its path relative to the tier's `dir`.
`deriveChanges` passes seeds relative to `dir` as well.
`newModuleIndex` then builds `bySuffix` from those dir-relative paths alone.
Take a tier with `dir: mypkg` whose tests write `from mypkg.core import f`.
`mypkg/core.py` is indexed as `core`, while the import asks for `mypkg/core` and its parent `mypkg`, and neither key exists.
A change to `core.py` therefore does not reach that test.
When some other importer reaches a test, the scope is narrowed without the missed test, and the narrowed gate skips it silently.
The landing gates still run whole, as D2's bound says, so the miss surfaces late rather than never.

### [LOW] BOM and lone-CR sources lose imports

**Location:** `internal/pythonimpact/lex.go#tokenize`

**Issue:** `isIdentifierStart` takes every byte ≥ 0x80, so a leading UTF-8 BOM joins the first word, and `﻿import a` is read as the name `﻿import`.
`\r` is treated as whitespace, and only `\n` ends a line, so a file with old-Mac line endings yields one logical line.
CPython reads both forms.
Both cause under-selection.

### [LOW] Comma-separated string `pytest_plugins` is read as one module

**Location:** `internal/pythonimpact/lex.go#readPytestPlugins`

**Issue:** The whole string body becomes one module path.
`pytest_plugins = "a.b, c.d"` gives `a/b, c/d`, which matches nothing.
So a change to `a/b.py` does not reach the conftest's tests.

### [LOW] Farm listener passes an empty language to the toolchain probe

**Location:** `internal/gatecli/farm.go:139`

**Issue:** The python row names no farm language by design (D1).
`farmBar` keeps every run local, but `lym gate farm listen` still calls `farmlisten.CallerToolchain("")`.
That call fails, the listener warns that "this machine's is unknown", and it then provisions a `Toolchain{Language: ""}`.
No run is misrouted, but the log names the wrong cause.

### [LOW] Dotnet-only wording left in comments python now shares

**Location:** `internal/gatecli/scope.go:56`, with `scope.go:40,44,70,182` and `tiers.go:57,297`.

**Issue:** `pythonScope` sets `noTests` and fills `moduleTargets` with test file paths, but these comments still describe only a dotnet share.

### [LOW] Blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md`

**Issue:** The `.py` entry in `sourceFilePattern` changes what the shell-edit deny refuses for every agent on every hub.
`buildcache.Trim` and the dobby upkeep call now read the scoper row.
`gate` covers neither.

## Rejected

- code-tests: no gatecli test drives the python row through `lym gate test` (MEDIUM). Rejected: the acceptance criteria ask for the row test and unchanged go and dotnet gatecli tests, and both are present. A miss in a narrowed python gate is caught by the landing gates, which run whole, so the break does not land wrong code. That makes it a missing single-case test, which the rubric says is no finding.
- code-tests: the fixture lacks parenthesized import lists, backslash continuations, `import a, b` and aliased list items (MEDIUM). Rejected on the same ground: a narrowed gate's miss is caught by the whole landing gates, and the criteria's list of D2 cases is covered.
- code-correctness (noted, not filed): a quote used as an f-string fill character runs `skipReplacementField` past the line end. Rejected as a finding: the form is rare, and the fork itself filed none.
- code-scope: no findings; every change traces to D1, D2 or D10, or is forced by one.

## Focus departures

None. Each focus entry was driven:
- the D2 closure, the Whole reasons and the tool-output filtering: F1, with the rest correct;
- the lexer forms: F2 and F3, with string prefixes, triple quotes, f-strings, continuations, parenthesized lists and relative imports traced correct;
- the scoper-name branches, the validation message and the python row: none left, and the row is as D1 sets it;
- `py` in `sourceFilePattern`, with `.go` and `.cs` unchanged;
- the tests: test economy applied, and the rejected items are above;
- the docs: they name no tooling.
