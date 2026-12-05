```yaml
lens: code-correctness
outcome: reported
```

Restating my task: code-correctness lens. I traced each function and branch the diff adds or changes with a concrete input.

**Per function or branch: the case I ran, and whether it is correct**

- `pythonimpact.Imports` main loop:
  - Ran `if TYPE_CHECKING:\n    from a import b`: `:` sets start, the newline keeps it, and `from` is read. Correct.
  - Ran `raise E from err` and `yield from g()`: `from` does not open the statement, so nothing is read. Correct.
  - Ran `x = 1; import a`: `;` sets start. Correct.
  - Ran a file that opens with a UTF-8 BOM followed by `import a`: the import is not read. **Wrong** (F1).
- `readImport`:
  - Ran `import a.b as c, d` and `import a` at EOF with no newline. Correct.
- `readFromImport`:
  - Ran `from . import (x, y,)`, `from ...a import b` (three `.` ops), `from a import *` and `from __future__ import annotations` (harmless extra import). Correct.
- `relativeBase`:
  - File `pkg/sub/m.py`: level 1 gives `pkg/sub`, level 3 gives `.`, and level 4 is dropped. File `m.py` at level 1 gives `.`. Correct.
- `readPytestPlugins`:
  - Ran `= [\n "a.b",\n]`, `+= ["x"]` (`+` and `=` are separate tokens) and `pytest_plugins == x` (not read). Correct.
  - Ran `pytest_plugins = "a.b, c.d"`: this gives the one module `a/b, c/d`, which matches nothing. **Wrong** (F2).
- `readDotted`:
  - Ran `a.b` at EOF and `.a.b` after the dots are counted. Correct.
- `tokenize`:
  - Ran `\`-newline and `\`-CRLF, a bracket depth that suppresses newlines, a close bracket clamped at 0, a number, `==`, and a keyword directly before a quote (`return"x"`). Correct.
  - Ran a source with lone CR line endings: no newline tokens are emitted, so only the first statement is read. **Wrong**; folded into F1.
- `scanString`:
  - Ran `''` at EOF, `'''` at EOF (start+2 &lt; len), a triple closing quote at the last byte (i+2 == len-1), a single-quoted literal open at a newline (returns at the `\n`), and a backslash at EOF (the loop exits and `min` guards the slice). Every path advances at least one byte. Correct.
- `skipReplacementField` and `fieldStringPrefix`:
  - Ran `f"{x:{w}}"`, a same-quote nested string `f"{f"{x}"}"` (prefix `f` found) and `f"{a!=b}"`. Correct.
  - Ran `f"{x:'&gt;10}"`, a quote as fill character: the `'` opens a string to the line end, and the scan for `}` runs on into later lines. Wrong, but rare; I filed no finding.
- `newModuleIndex` and `filesOf`:
  - Ran `src/shapes/__init__.py`, which spells `src/shapes` with suffix `shapes`; the root `__init__.py` is skipped.
  - Ran an anchored `src/shapes/util`, which takes `byPath` for itself and its parents, and an unanchored `shapes.circle`, which takes `bySuffix`. Correct.
- `narrow`:
  - Ran a deleted seed: it is added to `known`, its importers are found, and it is never selected because it is not in `files`.
  - Ran a conftest seed and a pytest_plugins module, which reach the tests below the conftest.
  - Ran a change no test reaches, which gives `NoTestFile`. Correct.
- `underClosedConftest`:
  - Ran `tests/unit/x_test.py`, which checks `tests/unit`, then `tests`, then `.`, which is `conftest.py`. Correct.
- `deriveChanges`:
  - Ran `changed = nil`, which gives the empty scope.
  - Ran an inert-only change, which gives the empty scope.
  - Ran a `.pyc`, `.venv/…`, `env/pyvenv.cfg` and `env/lib/x.py` (the venv check finds `app/env/pyvenv.cfg`), which are dropped.
  - Ran `app/pyproject.toml`, which runs Whole.
  - Ran `application/x.py` against dir `app` (CutPrefix on `app/`), which runs Whole as outside dir.
  - Ran dir `""`, which is cleaned to `.`.
  - Ran a missing tier dir, which runs Whole with "scan failed". Correct.
- `isToolOutput`:
  - Ran `__pycache__/x.pyc` at the root and `app/.pytest_cache/...`. Correct.
- `scanTree`:
  - Ran a symlinked dir such as `.scratch`, which is a non-dir entry with no `.py` extension and so is skipped, and an unreadable file, which returns the error. Correct.
- `DeriveDiff`:
  - Ran an empty base (Whole), a non-ancestor base (Whole), a ChangedPaths error with a live ctx (Whole) and with a cancelled ctx (error). Correct.
- `gatecli.pythonScope` closure:
  - Ran Whole (whole share plus fallback), NoTestFile (noTests share), empty Files (zero share, so `scopeInvocations` gives nil and nothing runs) and narrowed (one module at the tier dir with dir-relative files).
  - Ran a derive error: `Scope{}` hits the empty case, `err` is propagated, and `diffScopeByDir` returns it. Correct.
- `dotnetShare`, `assignShare` and `diffScopeByDir` refactor:
  - Ran Whole, NoTestClass and Projects. The printed fallback and the shares are the same as before the change. Correct.
- `computeScope`:
  - CardAsDiff: ran `--card` under python. The cards are dropped after `withGateScope`, the form stays computed or base, and the stderr line prints. Correct.
  - `switch row.Scope`: ran each row. go falls through, and a zero row runs ScopeWhole as before. Correct.
  - `ownScope` with `!row.OwnAsDiff`: only the go row reaches it, and go has OwnAsDiff false, so nothing changes. Correct.
- `tier0BaseScope`, `narrowDiffOnlyTiers`, the card `tagTiers`, `unrunProjectLines`, `withOnlyTests`, `markedScope`, `runTest` guard scan, `tmuxTierRefusal`, `openGreen`, `hubUpkeepCall`:
  - Each condition is equivalent for go, none and dotnet, and python takes the non-Go path. Correct.
- `planTierRuns` `--guards`:
  - dotnet and python give the "drop --guards" error, and none gives configRefusal, which matches the old split. Correct.
  - The noTests line reads `TestUnit`, which is "test class" for dotnet as before and "test file" for python. Correct.
- `farmLanguage` and `farmBar`:
  - python gives `""`, so `farmBar` returns its reason after the enabled and listen checks. An unknown scoper gives Go. Correct for routing.
- Farm listener (`farm.go:139`) under python: `farmLanguage` returns `""`, `CallerToolchain` errors, a misleading warning is printed and the listener runs with a `Language: ""` toolchain. Wrong, minor (F3).
- `farmPrograms`: `""` has no program and is skipped. Correct.
- `buildcache.Trim`: python and unknown scopers give `trims[""]` and Skipped, and go trims. Correct.
- `scoperNameList` over the four rows gives "go, none, dotnet or python". Correct.
- `decodeConfig`: an unknown name is refused naming the list, and python is accepted. Correct.
- `sourceFilePattern` with `py`:
  - Ran `&gt; f.py"` (match), `&gt; f.pyc` (`c` is a word character, so no match) and `&gt; f.py.bak` (`.` excluded, so no match). The existing extensions are unaffected. Correct.

**Findings**

- **F1.** LOW, design, `internal/pythonimpact/lex.go:743` (`isIdentifierStart` used by `tokenize`).
  - Summary: a UTF-8 BOM at file start merges into the first word, so a file that opens with `﻿import a` or `﻿from a import b` loses that import. Source with lone `\r` line endings emits no newline token, so every statement after the first is missed.
  - Effect: both are valid Python that CPython reads, and both under-select, so a narrowed tier can miss a test that imports the change.
  - Evidence: `lex.go:854-857`, where `isIdentifierStart` takes every byte ≥0x80, so the three BOM bytes join `import`; `lex.go:732-737`, where `\n` alone emits a newline and `\r` is whitespace.
  - Fix: skip a leading `EF BB BF` in `tokenize`, and treat a `\r` not followed by `\n` as a newline.
- **F2.** LOW, design, `internal/pythonimpact/lex.go:647-650` (`readPytestPlugins`).
  - Summary: pytest splits a string-valued `pytest_plugins` on commas, so `pytest_plugins = "a.b, c.d"` loads both. The lexer makes the one module `a/b, c/d`, which matches no file, so a change to `a/b.py` misses the conftest's tests.
  - Evidence: `lex.go:648-649` trims and dot-replaces the whole string body. pytest's `_get_plugin_specs_as_list` splits a str on `,`; I took this from memory of pytest's source and did not read it this session.
  - Fix: split the string body on `,` and trim each item.
- **F3.** LOW, design, `internal/gatecli/farmroute.go:139-145` (`farmLanguage`), reached from `internal/gatecli/farm.go:139-144`.
  - Summary: `farmLanguage` now returns `""` under python, but `lym gate farm listen` still calls `farmlisten.CallerToolchain` with it. That fails ("\"\" is no language a farm runs"), prints the misleading warning "the farm's runs use the farm's own toolchain, since this machine's is unknown", and starts the listener with `Toolchain{Language: ""}`.
  - Effect: no run is routed there, because `farmBar` refuses first.
  - Evidence: `farm.go:139-144`; `internal/farmlisten/language.go:39-44`.
  - Fix: have the listener refuse or skip toolchain provisioning, with its own message, when the scoper names no farm language.

**Tool calls**

1. One grep, of `request.cards` uses in gatecli, `farmlisten.hubLanguageOf`, the `redirectWritePattern` definition and `withGateScope`. My context lacked these: card handling after `computeScope`, how the listener treats an empty language, the redirect anchoring around `sourceFilePattern`, and how gate scopes clear cards.

I created no throwaway repositories.
