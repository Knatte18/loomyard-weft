```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix change set against its siblings, docs, tests and cross-references.

Sets left unchecked: none.

Findings:

1. **LOW**: `internal/shellguard/doc.go:110-112`, not changed by the fix but reached by F1. The foreign-script paragraph still says the row refuses "those every other language row names, and perl, ruby and php in every hub". The list now comes from the table's `unrowed_script_interpreters`, and a row that lists one lifts it for its own hubs, which `foreignscript.go` and `docs/languages.md` both say. The paragraph also leaves out that the row is built over the language table `Rows` is handed (F2).

2. **LOW**: `internal/shellguard/doc.go:78-80`, the twin of F3's reworded `pythonRefusal`. It says the steer and notice give the way forward "who can turn the switch off for the hub". It omits that the switch lifts the python row alone, and that a run session of a non-Python hub stays refused by the foreign-script row, which the steer now says.

3. **LOW**: `internal/languageconfig/doc.go:40`, another F3 sibling: "A Python-based rename tool needs shuttle.deny_python off, since the shell guard's python row refuses it otherwise." In a non-Python hub, turning the switch off is not enough for a run session, because the foreign-script row still refuses `python3`.

Extra tool calls (4):
- grep for deny_python promises across docs, contracts and packages: the sibling set of F3 was not in context. It returned nothing, so I repeated it in call 3.
- grep for perl/ruby lists, foreign-script, `Rows(` and `standingDeniesFor` callers: the member sets of F1 and F2 were not in context.
- grep for deny_python, plus the `foreign-script` paragraph and python mentions in `shellguard/doc.go`: that file was not in context.
- `sed` of `shellguard/doc.go` lines 72-88: the grep did not show the sentence about the switch.

I created no throwaway repository.
