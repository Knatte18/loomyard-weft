```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the round-1 fix change set.

Findings left unchecked by my own search: F5, F10, F11. Each concerns a single site, not a set.

- **LOW**: `internal/areaengine/template.yaml:2` (the `path_from_exec` clause) and `internal/areaengine/grants.go:25` (`GrantKindPathFromExec` doc).
  - F8 reworded the `AreaPath` doc and the contract bullet to "within an execute row or holds one", but these two twins still say `PATH` is built from "the directories the area may execute in".
  - That is the overstatement F8 named, in a milder form: a directory that only holds a single-file row is kept too, though the area may not execute everything in it.

I found no other missed members:
- **F2:** the other pane-creating sites either already use `paneShellLine` (`spawnargv.go:33`) or pass no command and take `default-command` (`spawn.go`).
- **F1, F4, F6, F12:** the searches showed no remaining stale wording for these.

Tool calls (3):
- `git grep` of pane-creation sites and `cfg.Shell`: my context lacked the package-wide list (F2).
- `git grep` of startup-file and `known_hosts` wording: my context lacked the repo-wide hits (F4).
- `git grep` of device, `PATH` and `grants` wording: my context lacked the repo-wide hits (F1, F6, F7, F8, F12).

No throwaway repositories created.
