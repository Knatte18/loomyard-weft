```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed.

One finding.

**LOW: `handToServer` in `internal/viewcli/open.go`, the new `if !started { live … spawnServer }` branch inside the poll loop.** Moving the spawn into the loop lets any poll, not only the first, start a server inside a re-exec's lock-free window, and then `open` can time out against a healthy server.

- **How it happens:** `beforeExec` (`internal/hubview/run.go`) writes the record, closes the listener, then releases the lock before it execs. An `open` running at that moment gets `errNoServer` from `handHub`, then reads `Live` as false. It sets `previousToken` to the token the re-exec'd image keeps, and spawns.
- **Result:** if the re-exec'd image wins the lock, the spawned `serve` is refused. `runningState` then skips the healthy server's record for the rest of the 15 s because its token equals `previousToken`, and `open` returns the timeout refusal. A rerun works.
- **Before the fix:** this needed the single initial `Live` read to land in the window. An `open` that had read the server as live never spawned.
- **Size:** the window is short and needs `open` to run just as a rebuilt binary is picked up.
- **Possible change:** when an earlier poll found the lock held, spawn only after two consecutive polls find it free.

I traced the other changed functions and found nothing wrong: `resolveWorkingHub`, `resolveHandedHub`, `listHubs`, `readHub`, `Origin`, `layoutPageURL`, `otherHubLinks`, `serveHub`, `serveLayout`, `validateLayoutName`, the column bound and `Tile.Unknown`. No caller is left broken. The `ignoreTitle` setting only meets `hx-get` swaps that stay on the same layout.

Outside my lens: `docs/hub-view.md` still says `/h/<shortname>` redirects to the hub's first layout. It now redirects to the first layout whose name passes.

No throwaway repository created.

Tool calls:
1. Grep for `viewconfig.` users, strictness-test mentions and `hubs.html` links: my context lacked the other consumers of `Tile` and the htmx links that `ignoreTitle` affects.
2. Read part of `cmd/lym/configstrictness_test.go`: my context lacked what its `internal/viewconfig` entry pins. It is a call-site list, which the new field does not affect.
