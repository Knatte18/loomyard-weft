```yaml
lens: code-correctness
outcome: reported
```

Code-correctness lens over the diff's Go and JS. These are static traces only; I ran nothing.

**Cases run**

| Function or branch | Case | Result |
|---|---|---|
| `PrimeOfHub` | unreadable or empty path; no child resolves | correct |
| `viewconfig.LoadConfig` | no file, `layouts: foo`, `layouts: []` | correct |
| `validateLayout` | size 0 or negative, unknown panel, `col: 10` with width 3 | correct |
| `validateLayout` | huge `col` | F5 |
| `validateLayout` + `findLayout` / `serveHub` | duplicate name, empty name | F1 |
| `viewconfig` parse | `colum: 6` | F4 |
| `layoutStylesheet`, `hubsPanel.Render` | two tiles; unreadable filter; no hubs | correct |
| `ServeHTTP` | wrong Host, no cookie, `//auth`, POST `/auth`, POST without Origin | correct |
| `serveAuth`, `serveStatic` | wrong or empty token; `..%2F` and `.` file names | correct |
| `serveHandedHub` | failed check, persist failure, repeated path | correct |
| `serveRoot` | no readable hub | correct |
| `serveRoot` + 409 page | first sorted shortname held by two hubs | F6 |
| `lookupHub` | 0 hubs, 2 hubs, hub with a cause | correct status; in a tile see F7 |
| `servePanel`, `serveStylesheet` | unknown panel, `w=abc`, no `.css` suffix | correct |
| `Run` | lock held, corrupt state, bind fallback, write failure, failed exec, serve error, drain timeout | correct |
| `startingState`, `listenLoopback` | dev hub, rejected hub, dev port | correct |
| `watchServer` | backoff, idle bound, exec failure | correct |
| `writeState`, `Live`, `WriteLauncher` | missing directory; file mode during write (temp file is 0600) | correct |
| `listHubs`, `checkHandedHub` | unreadable machine record, duplicate handed path, hub with no shortname | correct |
| `serveCommand`, `runServe`, `serveOptions` | idle bound below floor; `ErrRunning`; re-exec variable | correct |
| `resolveOpenDeps` | hub with no shortname | F2 |
| `runOpen`, `handToServer`, `handHub` | 204, 401, 422, 500, refused connection | correct |
| `runOpen` | spawned server exits early | F3 |
| `spawnServer`, `awaitOpener`, `view.js`, `auth.js` | start failure, opener cap, send error then success | correct |

**Findings**

**F1. LOW, design. `internal/hubview/pages.go:586` (`findLayout`), `:605` (`serveHub`).** The layout-name refusals never reach the page.
- With layouts `Now` and `now`, both tabs link to `/l/now`. `findLayout` returns index 0, so the second layout is silently unreachable and its "needs a name of its own" refusal never renders.
- With a first layout that has no `name`, `/h/<shortname>` redirects to `/h/<shortname>/l/`. That matches no route, since `{layout}` needs a non-empty segment, so the user gets a bare `404 page not found` with no key and no way forward.
- Evidence: `layout.go:168-175`, `pages.go:488-490` and `586`, `server.go:474`.

**F2. LOW, design. `internal/viewcli/open.go:540-542`.** `resolveOpenDeps` wraps every `resolveWorkingHub` error as "none resolves here … way forward: run it from a worktree of a hub".
- This includes `checkHandedHub`'s refusal for a hub with no shortname, when the user is already in one of its worktrees.
- The message then contradicts itself and carries two ways forward (`lym fabric shortname <name>`, then "run it from a worktree of a hub").
- A no-prime refusal also tells a CLI user to "reload the page".
- Evidence: `open.go:556-570`, `hubs.go:291-306`.

**F3. LOW, design. `internal/viewcli/open.go:621-638`.** A spawned server that exits at once is reported as a hang after the full 15 s.
- With an undecodable `state.json`, `Run` returns "remove `<path>` to start over", but only into `server.log`. `proc.Reap` drops the exit.
- `open` then says "did not answer … end that process if it hangs, then run lym view open again". There is no such process, and the retry fails the same way.
- The refusal does name the log, but not as the thing to read.
- Evidence: `run.go:899-902`, `open.go:596-601` and `634-635`.

**F4. LOW, design. `internal/viewconfig/config.go:82-84`.** A misspelt key inside a tile is dropped silently.
- `colum: 6` unmarshals with `Col` = 0, which passes `validateLayout`, so the tile is drawn over column 0 with no message.
- The unknown-key warning does not look inside list elements, since a list is one unit.
- A misspelt `width` or `panel` does get refused, though the message names the value and not the key.

**F5. NIT, design. `internal/hubview/layout.go:184`.** `tile.Col+tile.Width > gridColumns` overflows for a `col` near `MaxInt`, so the tile passes. `tile.Col > gridColumns-tile.Width` does not overflow once width has been bounded.

**F6. LOW, design. `internal/hubview/templates/refusal.html:99`, `pages.go:513-517`.** The "All hubs" link can lead back to the same refusal.
- `/` redirects to the first hub with a shortname and no cause, even when two hubs share that shortname.
- Hubs are sorted by shortname, so with duplicates on the first one, `/` gives 409. The 409 page's "All hubs" link goes to `/` again, and no other hub is reachable from there.
- The same applies when the first hub's layouts do not read.
- Plan card 4 specifies this redirect rule, so the narrow fix is to skip shared shortnames or to list the other hubs on the refusal page.

**F7. LOW, design. `internal/hubview/pages.go:545-557`.** A panel refresh that gets 409 or 422 from `lookupHub` receives a whole `refusal.html` document, and the meta config tells htmx to swap it into the tile.
- htmx applies the response's `<title>` to the page, so the tab title becomes "The hub x cannot be read".
- It stays that way after the hub recovers, because a panel fragment carries no title.

`serve --lock-wait 0` would report "another server is running" with the lock free, but the flag is hidden, so I did not raise it.

Tool calls (1): `fsx.AtomicWriteBytes` and `configengine`'s unknown-key warning, to check the file mode during a state write and whether misspelt tile keys are reported. Neither was in the reading manifest. I created no throwaway repository.
