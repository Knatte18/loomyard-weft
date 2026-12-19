```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed.

1. **LOW: `foreignScriptRow` in `internal/shellguard/foreignscript.go`, now fed by the new `languages` parameter of `Rows`.** A table that `Parse` accepts can make `Rows` panic or render broken text.
   - **Panic:** take a table with no `unrowed_script_interpreters` key, where only the hub's own row lists interpreters, or no row does. `foreignScriptInterpreters` then returns nil, `last` is -1, and `interpreters[:last]` panics.
   - **Broken text:** with exactly one refused interpreter, `strings.Join` of an empty slice gives the steer `a  or perl run is refused…`.
   - **Why the fix introduced it:** before the fix, the hard-coded `perl, ruby, php` list meant there were always at least three.
   - **Reach:** latent, since production passes only the shipped table. A test or future caller handing in a small parsed table hits it. The new claiming-hub test avoids it only because it keeps `perl`.

2. **LOW: the new clause in `pythonRefusal` (`internal/shellguard/rows.go`), repeated in `template.yaml` and `docs/overview.md`.** It says that in "a hub whose language is not Python a run session stays refused Python by the foreign-script guard".
   - With no gate hub file, or with a fallback load whose scoper names no row, the language is the zero row.
   - `Rows` then adds no `foreign-script` row, so `deny_python: false` does let Python through there.

I found no other problems:
- **Callers:** every `Rows`, `standingDeniesFor` and `guardCandidates` caller passes the arguments in the new order. The last gate run, vet included, was green.
- **Codex wiring:** `languages` reaches both `installedGuards` and the launch manifest.
- **Parse refusals:** the two new refusals behave correctly on the inputs I traced.
- **New tests:** the parser rows, the claiming-hub row, `InteractiveInAGoHub` and the Claude interactive assertion each failed in the red-check with their code broken.

Tool calls: none. Throwaway repositories: none.
