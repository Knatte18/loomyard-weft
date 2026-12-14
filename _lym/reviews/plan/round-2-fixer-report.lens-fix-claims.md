```yaml
lens: fix-claims
outcome: reported
```

Task: fix-claims lens over the card 7 edits.

**LOW** — `_lym/plan/07-viewcli-verbs.md`, `serve` paragraph: "before `hubview.Run`, and so before anything starts a child".

- **Problem:** the "and so" does not follow. Root's `PersistentPreRunE` runs before `serve`'s `RunE` and calls `seedStencils` (`cmd/lym/main.go:282`).
- **Evidence:** unless the command carries `clihelp.SkipStencilSeedAnnotation`, that pass resolves geometry with `git rev-parse` (`cmd/lym/stencilseed.go:37`, `:51-55`). From a hub worktree it goes on to `seedStencilsAt` with `boardengine.SpawnSync` (`:62`). The card does not give `serve` the annotation.
- **Effect:** `spawnServer` runs `serve` in the state directory, so the case needs a hand-run `serve` from a hub. I did not read `seedStencilsAt` to see whether a detached child is left running there.
- **Possible change:** say "before `serve` starts a child of its own".

The other added claims hold:
- **Bounds:** the board server's `LockWait` is 5 seconds and its idle bound 30 minutes (`internal/boardserve/run.go:28-30`).
- **Test:** card 4 says each request that passes the cookie check stamps the idle time, so requests every second keep the first server alive under a 10s bound. Once they stop, its watch loop ends it well inside a minute.

Tool calls:
1. `grep` of `cmd/lym/main.go`'s `PersistentPreRunE`: the hooks that run before `RunE` were not in context.
2. `grep` for the idle bound in `internal/boardserve` and `internal/boardcli`: the 30-minute value was not in context.
3. `grep` for `seedStencils` in `main.go`: found no definition there.
4. `grep` for `seedStencils` across `cmd/lym`: needed its body to see what it spawns.
