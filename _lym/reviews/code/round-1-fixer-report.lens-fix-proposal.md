```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fix carried out (F1, F2, F3, F7, F8, F9).

1. **LOW: F1 with F2, `foreignScriptRow` in `internal/shellguard/foreignscript.go`.** A parsed table can now make `Rows` panic.
   - Case: a table with no `unrowed_script_interpreters` key, where only the hub's own row lists interpreters, or no row does. `foreignScriptInterpreters` returns nothing, `last` is -1, and `interpreters[:last]` panics.
   - With exactly one interpreter, the steer reads `a  or x run is refused`.
   - Before the fix, the constant `perl, ruby, php` list made both cases impossible. Now the key is optional in `Parse`, and `Rows` takes any table.
   - The shipped table is not affected.

2. **LOW: F3, `pythonRefusal` in `rows.go`, repeated in `template.yaml`, `docs/overview.md:967` and the `configcli.go` help.** "A hub whose language is not Python" overstates which hubs refuse Python.
   - `Rows` adds the foreign-script row only when `language.Name != ""`.
   - A hub with no `gate.yaml` gets the zero row from `LoadLaunchGuards`. There `shuttle.deny_python: false` does let a run session use Python, although the hub's language is not Python in lym's terms either.
   - The `none` row is covered correctly. The gap is only the hub with no gate config.

3. **LOW: F7, the shared-interpreter refusal in `Parse`.** The proposal blocks a legitimate future row.
   - Case: a `javascript` row beside `typescript` has its own source extensions (`.js`) but the same `node` interpreter. It now fails to parse, so neither hub can be given `node` through its row.
   - The other way to meet the finding's premise is to subtract the hub's own `Files.ScriptInterpreters` from the rowed ones too, as the unrowed loop already does.
   - No shipped row is affected.

I found nothing wrong in the F2 threading, the F8 sentence or the F9 assertions. The other `deny_python` mentions in `docs/python-hub.md` concern Python hubs and still hold.

Tool calls:
- One `grep` for `deny_python` across `docs`, `contracts` and `plugins`, because my context only had a search for two specific phrases. I created no throwaway repositories.
