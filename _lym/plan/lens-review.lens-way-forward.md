```yaml
lens: way-forward
outcome: reported
```

The plan's cards add 13 refusal, stop or recovery points, and I found 9 problems with them: 3 MEDIUM and 6 LOW.

**MEDIUM — Card 5 (`hubview-lifecycle`), step 5, the recovery after a failed re-exec: the server cannot "go on" from the state `beforeExec` leaves.**
- `beforeExec` closes the listener, the HTTP server and the lock, and only after that does the exec run.
- `internal/selfexec/selfexec.go:88-99`: `failed` runs after an exec that failed, so it runs after `beforeExec`. The identity is then marked failed and is never exec'd again (`w.hasFailed`).
- The process left behind has no listener and no lock, and it loops until its 30-minute idle bound passes. During that time no page gets an answer, and `ReexecEnv` stays set in its environment.
- The way forward is for `failed` to log the error and end `Run`. A later `lym view open` then sees the lock free and starts a fresh server. The other fix is to defer the close until the exec is certain, which `CheckWith` does not allow.

**MEDIUM — Card 7 (`viewcli-verbs`), `open`'s wait: it can time out while a server is running, and the timeout names no next step.**
- `open` skips a state that carries the previous server's token.
- Here is how that happens. A server's lock is free between a re-exec's `beforeExec` and the re-exec'd image taking the lock again. In that window `open` sees no server and spawns one. If the re-exec'd image (`KeepIdentity`, same token) wins the lock, the spawned serve returns `ErrRunning`. The live state then carries the token `open` skips, so `open` waits the full 15 seconds and fails.
- Card 7 states no message for that timeout, and none for a failed spawn either. `internal/boardcli/serveopen.go:243-244,293-294` shows what they need: the server log path, its pid, and "run lym view open again". Running `open` again works, because the lock is then held and no token is skipped.

**MEDIUM — Cards 4 and 6, a recorded hub carrying a `Cause` (no prime resolves from it): its page routes are unspecified.**
- Card 6 builds such a hub with `Cause` set and no `ConfigDirs`.
- Card 4's `/h/<shortname>` and `/h/<shortname>/l/<layout>` call `viewcli`'s `LoadConfig(hub.ConfigDirs)` with no branch for `Cause`.
- `GET /` redirects to the first live hub in `ListHubs` order. When that hub is a broken one, the operator lands on an unstated answer: a template read over zero dirs, or an error.
- The fix is to state that a hub with a `Cause` answers a page showing the cause (with a way forward, see the PrimeOfHub item below), and that `/` picks the first hub without a cause.

**LOW — Card 4, the 401 for a missing or stale cookie, and the 401 on `/auth` for a wrong token: neither names a way forward.**
- A fresh serve after an idle exit draws a new token (Card 5, step 2). Every bookmark, every open tab, and the old `launcher.html` then get 401.
- `view.js` shows the `lym view open` line only on a refresh in a page that has already loaded. A full navigation to a bookmark gets the bare 401.
- Running `lym view open` does recover the state. The 401 body should say so.

**LOW — Card 4, the 421 Host refusal, the 403 Origin refusal, and the 404 for an unknown shortname or layout: none names a next step.**
- A bookmark of a layout that was later renamed, or of a hub that is gone, ends at a bare 404.
- The fix is to name the hub's first layout (`/h/<shortname>`), or `/` to reach the hub list.

**LOW — Card 4, the 422 for a `view.yaml` that does not read: nothing names the next step.**
- The page is said to name the layout, tile, panel and size. A YAML or unmarshal error has no tile or panel.
- Card 3's way forward (change `view.layouts` with `lym config view` from the prime) is attached only to the validation refusals.
- Also, `validateLayouts(cfg)` returns one error for the whole config. One bad layout therefore refuses every layout of that hub, not only "the layout" D4 names.

**LOW — Cards 6 and 7, `checkHandedHub`'s refusal of a Bolt record that reads no shortname, which `open`'s `handHub` relays as "the server's cause": no next step names what writes the shortname.**
- A same-repo hub whose creel daemon never ran reaches this refusal. The way forward should name the step that records the shortname.
- The other branch is a path with no prime. `PrimeOfHub`'s cause names no way forward either (next item).

**LOW — Card 1, `PrimeOfHub`'s error "no worktree of the hub %s resolves, so its prime is unknown": it carries no way forward.**
- Card 1 keeps it word for word.
- Cards 4 and 6 then show it as the hubs panel's one-line cause and as the `POST /hubs` refusal, still with no next step.

**LOW — Card 7, the browser opener's failure: no way forward.**
- The card states no message for an opener that fails. `boardcli`'s `openerFailure` names opening the launcher by hand.

**Other, outside my lens**

Card 4's `CookieName` is one fixed name, `lym_view`. Browsers send a `127.0.0.1` cookie to every port and do not scope it by port. A dev-mode server (D15, whose ports Card 5 keeps) and a server without dev mode would therefore overwrite each other's cookie on each `/auth`. Each would then answer the other's pages 401. A per-port cookie name avoids that.

Tool calls:
- I read `internal/selfexec/selfexec.go:60-132` to confirm when `failed` runs relative to `beforeExec`; my context held only the API summary, not the body of `CheckWith`.
