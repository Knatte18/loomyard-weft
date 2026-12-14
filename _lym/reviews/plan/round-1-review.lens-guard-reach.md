```yaml
lens: guard-reach
outcome: reported
```

Lens: guard-reach. I traced every guard, refusal and branch the cards add from a real entry point to see whether its state can occur, and whether the same site recurs on a path the card leaves unguarded.

**Per guard, reachable or not**
- **Card 1, `PrimeOfHub`'s "no worktree resolves" error:** reachable through a recorded hub directory that holds only `_bolt` (forget.go:218-232).
- **Card 3, `validateLayout` refusals:** reachable through an operator-edited `view.yaml`. The refusals are an empty or invalid segment, a duplicate segment, a negative column or row, `Col+Width>12`, an unknown panel, and a tile below the panel's smallest size. A tile missing a key never reaches them, because `LoadConfig` refuses it first (configengine doc.go:10).
- **Card 3, hubs panel `unreadable` filter:** reachable through the filter link. A hub with no shortname is reachable through an undecodable `hubs.json` (`hubregistry` `refuseUnreadable`).
- **Card 4, 421 for a wrong Host:** reachable.
- **Card 4, 401 for a missing or wrong cookie:** reachable, including after a restart that drew a new token.
- **Card 4, 403 for a POST with another Origin or none:** reachable.
- **Card 4, `/auth` 401 for a wrong token:** reachable.
- **Card 4, `/` with no hub fit to open:** reachable.
- **Card 4, `/h/<sn>` 409 for two hubs of one shortname:** reachable. `Live` keeps both entries while each Bolt record reads its own recorded shortname.
- **Card 4, `/h/<sn>` 404 and 422 for a hub with a cause:** reachable.
- **Card 4, unknown layout 404, unreadable config 422, refused layout 422:** reachable.
- **Card 4, panel route 422 for a size below the smallest or an unknown panel:** reachable only by a hand-written URL, since the frame renders validated sizes. That is still reachable.
- **Card 4, `POST /hubs` 422 and "counts once":** reachable.
- **Card 4, the same guards on `/h/<sn>/l/…`, `/s/…`, `/p/…`:** the 409 and the cause guard recur there unguarded (finding 1).
- **Card 5, `ErrRunning`:** reachable by a second serve, and by a re-exec'd image that lost the lock window.
- **Card 5, `KeepIdentity`:** reachable through `ReexecEnv`.
- **Card 5, dropping `Dev` paths and skipping `DevPorts`:** reachable only from a D15 state file. The card names that input.
- **Card 5, `failed`:** reachable when an exec fails (selfexec.go:92-98).
- **Card 5, idle exit:** reachable, but in the wrong state at start-up (finding 2).
- **Card 5, `Live` on a missing directory:** reachable.
- **Card 6, `checkHandedHub` refusals (no prime, no shortname):** reachable.
- **Card 6, a recorded hub's cause:** reachable.
- **Card 6, the unreadable machine record entry:** reachable.
- **Card 6, the stale entry:** never reaches `listHubs`, because `Live` drops it first. No guard needed.
- **Card 7, `refuseRunAgent`:** reachable through `LYM_STRAND_NAME`. The spawned or re-exec'd serve inherits the operator's or orch's environment, so it passes.
- **Card 7, `open` refused outside a hub:** reachable.
- **Card 7, spawn failure, 15-second wait timeout, refused hand, opener failure:** all reachable.
- **Card 7, `--idle-bound` floor:** reachable.
- **Card 7, `serve` running from the state directory, outside any hub:** the root's pause gate returns without installing when `lymcwd.Resolve` fails (tendercli/gate.go:63-75), so nothing holds `serve`. Reachable as the card intends.
- **Card 7, `open`'s readiness check:** it can pass before the server has bound its port (finding 3).

**Findings**

1. **MEDIUM — consistency — cards 4 and 3 (`plan:internal/hubview#Server.ServeHTTP`, `hubview#Hub`)**
   - **Summary:** The 409 for two hubs of one shortname and the 422 for a hub with a cause guard only `GET /h/<shortname>`. The same hub lookup recurs unguarded on `/h/<sn>/l/<layout>`, `/h/<sn>/s/<layout>.css` and `/h/<sn>/p/<panel>`, which a bookmark or a tile's refresh reaches directly.
   - **Cause hub:** on the layout route it carries a zero `ConfigDirs`, so `viewconfig.LoadConfig` fails with "neither an anchor nor a board dir was told". The page then shows a misleading 422 naming `view.layouts`. That contradicts card 3's claim that a zero `ConfigDirs` is one "which no route reads".
   - **Shared shortname:** on these routes the card leaves unsaid which of the two hubs is served.
   - **Evidence:** internal/configengine/config.go:199-205; card 4's routes list; card 3's `Hub` paragraph.
   - **Fix:** card 4 resolves every `/h/<shortname>/…` route through one lookup that answers the 404, 409 and 422 before the route's own work.

2. **MEDIUM — design — card 4 (`plan:internal/hubview#Server.lastRequest`), with card 5 (`watchServer`)**
   - **Summary:** `lastRequest` is stamped only by authorized requests, and no initial stamp is stated. Before the first request the idle check computes `Now − zero time`, which is past any bound, so the idle exit fires at the first wake, a second after start. That can happen before `open`'s `POST /hubs` arrives, and again after each re-exec.
   - **Evidence:** the board server stamps `lastAPI: cfg.Now()` in `NewServer` (internal/boardserve/server.go:76-89). Card 4 states only per-request stamping.
   - **Fix:** card 4 states that `NewServer` sets the last request to `Now()`, and card 5's idle row starts its fake clock from there.

3. **MEDIUM — design — cards 5 (`plan:internal/hubview#Run`) and 7 (`plan:internal/viewcli#runOpen`)**
   - **Summary:** Card 7's readiness check is "a state whose process runs and whose lock is held, skipping a previous token". It can pass on card 5's step-2 write, which holds the new token, the lock is already taken, and the PID and port still come from before the bind.
     - A recycled or own PID with a port that is not yet bound, or a port that step 3 then moves off, sends `handHub` to a dead or foreign listener.
     - `handHub` "doubles as the probe" outside the wait, so `open` refuses instead of waiting.
   - **Evidence:** boardcli probes inside the bounded wait (internal/boardcli/serveopen.go, `answeringState`), and boardserve writes its state once, after the bind (internal/boardserve/run.go `Run`).
   - **Fix:** card 5 checks the handed paths in step 2 but writes the record once, after the bind. Or card 7 retries `handHub` inside its bounded wait.

4. **LOW — design — card 5 (`plan:internal/hubview#TestRun`)**
   - **Summary:** The row "a `CheckBinary` that calls `beforeExec`" without `failed` builds a state production never reaches. A real exec either replaces the process or calls `failed`. In that row the first `Run`'s loop keeps waking with its listener and lock closed, and it rewrites the state file while the row's "following `Run` with `KeepIdentity`" runs.
   - **Evidence:** selfexec.go:89-99 (`beforeExec` is always followed by an exec, or by `failed` on error).
   - **Fix:** take the `KeepIdentity` follow-up from the `beforeExec`-then-`failed` row, or have `watchServer` return once `beforeExec` has run.

Tool calls:
- `grep` of `tendercli.InstallNetworkGate` and cmd/lym's `runCommand`/`detachedChild`/`pauseSlugOverride`: to check whether the root's pause gate guards a `serve` run from the state directory. The manifest held only the one-line `installPauseGate` wrapper.

No throwaway repositories were created.
