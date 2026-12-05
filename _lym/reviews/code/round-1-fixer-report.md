---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

## Changes

- **F1** (`internal/pythonimpact`): `narrow` and `newModuleIndex` take the tier dir.
  `bySuffix` is keyed by every trailing part of the worktree-relative module path, so the tier dir's root `__init__.py` is indexed under it.
  The fixture gained `app/__init__.py` and `app/flat/test_dotted.py`.
  The flat-layout row of `TestDeriveChanges` expects the new test too, and a new row changes `app/__init__.py`.
  The package doc, the `Import.Anchored` comment and `_lym/landing/summary.md` say "worktree-relative".
- **F2** (`lex.go`): `tokenize` drops a leading BOM, and a lone CR ends a line, a comment and an unterminated single-quoted string.
  CRLF stays one line end.
- **F3** (`lex.go`): `readPytestPlugins` splits each string at commas and trims each item.
  The unverified fact holds: pytest's `_get_plugin_specs_as_list`, read in an installed `_pytest/config/__init__.py`, returns `specs.split(",")` for a string.
  It does not trim, so trimming can only widen a selection.
- **F4** (`internal/gatecli/farm.go`): with no farm language the listener skips the toolchain probe and logs once, at info level, that the farm runs none of the tiers.
- **F5** (`internal/gatecli/scope.go`, `tiers.go`): the named comments cover any scoper that selects tests.
  The `computeScope` comment's "A --card is read from the plan first, under either scoper" was reworded with them, since a scoper that runs `--card` as the diff scope reads no plan.
- **F6** (`_lym/landing/summary.md`): `**Blast radius:** hub`; `lym loom validate-description` passes.
- **Self-check fix** (`internal/pythonimpact`): a relative import now links the tier dir's own `__init__.py`,
  including a `from . import *` at the tier root, which now yields an `Import` with an empty `Module`.
  The fixture gained `app/test_star.py`, and the root-package row expects it and `tests/test_square.py`.

## Red checks

- With the worktree-relative join in `newModuleIndex` removed, both the flat-layout row and the root-package row of `TestDeriveChanges` failed on tier0.
- With the empty-module relative import dropped in `readFromImport`, the root-package row failed, missing `test_star.py`.
- With the root-package link in `filesOf` broken, the same row failed, missing `test_star.py` and `tests/test_square.py`.

## Verification

- `internal/pythonimpact`, tiers 0 and 1: passed after the last change.
- `internal/gatecli`: tier0 passed after F4 and again after F5; tier1 filtered to `Farm` passed after F4.

## Self-check

- fix-code-correctness: no findings.
- fix-proposal, MEDIUM, relative imports did not reach the tier root's `__init__.py`: fixed as proposed.
- fix-consistency, LOW, the same gap: merged with the finding above, fixed.
- fix-consistency, LOW, a line over the length limit in `_lym/landing/summary.md`: fixed.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
