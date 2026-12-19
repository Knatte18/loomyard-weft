```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code this fix changed (fix-code-correctness lens).

No correctness findings in the code or tests:
- **`Rows` guard:** the zero row and the `none` row add no foreign-script row, and `go`, `python` and the other rows with extensions still add one.
- **Callers:** the claude `init` uses the first shipped row (go, `.go`), so its switch check still sees the row. The `foreignscript.go` and `rows.go` text checks are unaffected.
- **Tests:** the `claiming`/`alone` yaml rows now carry `.rb`, so those cases are not emptied by the new guard. The `none` assertion and both engine seeds failed under the parent's red-check breaks.

Two wording findings:
- **LOW**, `docs/languages.md`, the paragraph after the `build_config` bullet (not edited, but reached by the change): "The shell guard also reads the hub's own row, for the one list a hub's sessions may call: its `script_interpreters`." This is now incomplete. `Rows` also reads the hub row's `source_extensions` (`if len(language.Files.SourceExtensions) > 0`) to decide whether to add the row at all.
- **LOW**, `internal/languageconfig/doc.go:42`: "refuses Python to a run session of a non-python gate.scoper whose row lists source extensions" says the session belongs to a scoper and drops the hub. Something like "of a hub whose scoper's row lists source extensions and is not python" says what is meant; it needs splitting to fit the line limit.

Tool calls: none; throwaway repositories: none.
