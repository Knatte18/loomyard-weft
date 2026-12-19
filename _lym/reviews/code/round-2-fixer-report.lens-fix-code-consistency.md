```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1 change set against every text and caller that describes the foreign-script row's condition.

Unchecked sets: none. F1 is the only finding, and I searched its set (texts stating who gets the row) across the repository.

1. **MEDIUM**, `contracts/stencils/loom/loom-fragment-run-limits.md:36-38` (not touched by the fix).
   The stencil still says "the shell guard refuses a run session the interpreters of every other language".
   That is now false for a `none`-row hub, which gets no row and keeps every interpreter.
   `none` is the template default (`internal/gateslot/template.yaml:64`).

2. **MEDIUM**, `internal/langtable/languages.yaml:8-9` (not touched).
   The comment says of `perl`, `ruby` and `php`: "The shell guard refuses them to every run session, until a row lists one".
   `Rows` now adds no row when the hub's row has no source extension (`internal/shellguard/rows.go`, `if len(language.Files.SourceExtensions) > 0`), so such a hub's run sessions are not refused them.

3. **LOW**, `docs/languages.md`, the paragraph after the `build_config` bullet (not touched).
   It says the shell guard reads the hub's own row "for the one list a hub's sessions may call: its `script_interpreters`".
   The guard now also reads that row's `source_extensions`, to decide whether to add the row at all.

4. **LOW**, `internal/languageconfig/doc.go:42` (rewritten by the fix).
   "refuses Python to a run session of a non-python gate.scoper whose row lists source extensions" says the session belongs to a scoper.
   It belongs to a hub. The intended text is "a hub whose gate.scoper names such a row".

Tool calls beyond context:
- `git grep` for texts describing the foreign-script row: my context held only searches limited to `internal` and `docs`, with narrower phrases.
- `git grep` for `deny_python` in docs and yaml, plus the `languages.yaml` comment and the run-limits stencil lines: my context had not shown them.

No throwaway repositories created.
