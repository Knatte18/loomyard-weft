```yaml
lens: guard-reach
outcome: reported
```

Lens: guard-reach. For each guard, refusal and branch the cards add, I traced whether a real entry point can reach the state it guards, and whether the guarded site recurs unguarded elsewhere.

**Findings**

1. **BLOCKING** — Card 5 (`05-hubview-lifecycle`), `Run` step 5 and the `reexec-identity` Shared Decision.
   Summary: the failed-exec branch says "a failed exec is logged and the server goes on". The server cannot go on: `beforeExec` has already closed the listener, the HTTP server and `server.lock`.
   Evidence:
   - `internal/selfexec/selfexec.go:89-99` (`Watcher.CheckWith`) runs `beforeExec()` first, then `w.exec(...)`. On an error it calls `failed(err)` and returns, so the process keeps running.
   - Card 5 puts the closing of the listener, HTTP server and lock, and the setting of `ReexecEnv`, inside `beforeExec`.
   - The guarded state, a server still serving after the failed exec, therefore cannot occur. The process is left with no listener and no lock, and `ReexecEnv` stays set. Its watch loop and idle check go on until the idle bound, while every page fails.
   - A second `lym view serve` can then take the lock beside it.
   - Real input: the replaced binary is unexecutable (wrong arch, permission, a half-written file). `CheckWith` records the identity as failed, but this server's lifecycle is already torn down.
   - Fix direction: the card's `failed` callback must end `Run`, so the process exits and the next `open` starts a fresh server. The other route is to rebind and retake the lock.

2. **MEDIUM** — Card 6 (`06-viewcli-hub-list`) `listHubs` against Card 4 (`04-hubview-server`) `GET /`, the picker, `/auth` and the hubs panel.
   Summary: the hub-less entry Card 6 adds for an unreadable machine record is guarded only in the hubs panel. Card 4's routes treat every `ListHubs` element as a hub with a shortname.
   Evidence:
   - Card 6: "A machine record that cannot be read gives one hub-less entry whose `Cause` names it". The record is unreadable when `hubregistry.refuseUnreadable` wraps an `ErrDecode` (`internal/hubregistry/hubregistry.go:209-216`).
   - Card 4 `GET /` redirects to `/h/<shortname>` of "the first live hub in `ListHubs` order", and Card 6 states no order for this entry.
   - If the hub-less entry comes first, `/` redirects to `/h/`. The picker also lists an entry with an empty shortname and path. Neither card says the `/` redirect or the picker skips an entry with no shortname.

3. **LOW** — Card 5 `Run` steps 2–3, the `Dev` and `DevPorts` branches.
   Summary: in this part no writer sets a `Dev` mark or a `DevPorts` entry. Card 5 writes them empty, and D15's dev mode is another part's.
   Evidence:
   - Card 5: "`DevDir` and `DevPorts` (D15's, read and kept, written empty here)".
   - The branches "drops every path marked `Dev`" and "not one of `DevPorts`" are reached only by a state file another part's server, or a hand edit, wrote.
   - D1 asks for them, so this is not a defect of scope. The card's Intent names no reaching input beyond its own hand-built `TestRun` rows.

4. **LOW** — Card 4, the cookie guard on `GET /static/<file>` during `/auth`.
   Summary: the guard is reachable and the cookie is present, but no card states the reason. `auth.html` loads `/static/auth.js`, and "every route but `/auth` needs the cookie".
   Evidence:
   - The script request comes from the server's own origin after the 200 that set the cookie. A `Strict` cookie goes with that same-site subresource request, so it passes.
   - Card 4 states this neither for `auth.js` nor for the frame's static assets. An implementer could exempt `/static/`, which is harmless, or doubt that the guard holds. A sentence in the card would settle it.

**Every other guard is reachable**
- Host 421, cookie 401 and Origin 403, absent Origin included.
- `/auth` wrong token 401.
- `GET /` with no live hub.
- `/h/<shortname>` 409 for two live hubs of one shortname:
  - `Records.Record` keeps two same-shortname clones, since `entryGone` drops neither.
  - A handed hub reaches it through `checkHandedHub`.
- Unknown shortname and unknown layout 404.
- Layout 422 from an operator-edited `view.yaml`.
- Panel size 422 from a hand-crafted URL.
- `POST /hubs` 422, from a hub whose Bolt record lacks a shortname.
- `validateLayouts`' rows.
- `ErrRunning`, from a second serve or the re-exec window.
- `KeepIdentity`: `CheckWith` passes `os.Environ()` after `beforeExec`.
- The run-agent refusal and open's refusal outside a hub.
- The `--idle-bound` floor.

**Tool calls**
- Read `internal/selfexec/selfexec.go:60-132`. My context had only the subagent's summary of `CheckWith`, not the order of `beforeExec`, `exec` and `failed`, which finding 1 rests on.
