```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check that each set-shaped finding's fix covers every member.

Findings left unchecked: none. F1 (key-name sites), F2 (runner wiring sites), and F4, F5 and F7 (statements of the tail size, the list names and the exit wording) were rerun.

**LOW**: the `RenameCheckRunner` doc comment in `internal/languageconfig/renamecheck.go` was not updated with the F7 change.
It says "err is non-nil only when the command could not run to an exit, as on a failed start or a timeout".
A signal-killed command never exits, yet returns `(-1, nil)`.
`CheckRenameTools` now treats that pair as "was killed by a signal", so a runner implementer cannot learn the `-1` convention from the type's contract.
The fix is one sentence there saying that an exit code of -1 with a nil err means a signal killed the command.

No other misses:
- **F1:** no literal or duplicate rendering of `language.rename_checks` is left. The `rename_tools` literals are outside the finding.
- **F2:** both production `RenameTooling` constructions (`loomcli/wiring.go:904`, `webstercli/wiring.go:250`) use the env runner. Begin and recover take `c.rename`, and the nil-Run fallback keeps the inherited environment, as the review asked.
- **F4 and F5:** the search found no stale "1000 bytes" or two-list statement in `internal`, `docs`, `cmd` or `PATTERN*`.

Tool calls (3):
- Grep for `rename_checks` key-name sites: my context had no repo-wide search for the literal after the edit.
- Grep for runner wiring and construction sites: the earlier search predates the edits.
- Grep for stale tail-size, list and wording statements: my context had not searched docs or comments for them.

No throwaway repositories created.
