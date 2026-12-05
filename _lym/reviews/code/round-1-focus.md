---
round: 1
focus:
  - "internal/pythonimpact/derive.go and narrow.go: does the closure follow D2 — suffix matching of a module and its parents plus `from a.b import c` as `a.b.c`, deleted and renamed-away paths joined into the matched set, and a `conftest.py` selecting every test file below its directory?"
  - "internal/pythonimpact/narrow.go: does every Whole reason in D2 hold (empty or non-ancestor base, a changed path neither inert nor `.py`, a `.py` outside the tier's `dir`, a failed git read, scan or source read), and are inert-only and empty diffs the empty scope and an unreached diff NoTestFile?"
  - "internal/pythonimpact/derive.go: are `.venv`, `__pycache__`, `.pytest_cache`, a `pyvenv.cfg` directory and `.pyc` files dropped from both the changed paths and the scan, and are `.git`, `_lym`, `.lym` and `.scratch` skipped by the scan?"
  - "internal/pythonimpact/lex.go: does the lexer handle string forms of every kind (prefixes, triple quotes, f-strings), line continuations, parenthesized import lists, relative imports resolved against the importing file's directory, and `pytest_plugins` string items, without reading imports inside strings or comments? Look for unterminated-input and off-by-one failures."
  - "internal/gateslot/scoper.go and the gatecli, buildcache and beamcli diffs: does any site still branch on a scoper name literal, does each existing go and dotnet behaviour read the same through the table, and does the python row set red-first mode unsupported, no farm language, none of Go's extras, and own and card running as diff with a stderr line for card?"
  - "internal/gateslot/config.go: does the validation message name the table's names, and is an unknown scoper still refused?"
  - "internal/shellguard/rows.go: does `py` join the source-file pattern without changing how `.go` and `.cs` are refused?"
  - "Tests against the acceptance criteria: the table-driven gateslot and gatecli test for each row, the pythonimpact fixture-tree test, and the shell guard redirect test. Apply the test-economy bullet to the new tests."
  - "docs/overview.md and the gatecli doc.go diff: do they follow the repository's constraints without naming the tooling that wrote the change?"
---

Scope is the decision record's D1, D2 and D10. The lexer and the closure carry the most new logic, so they come first.
