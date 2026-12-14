```yaml
lens: interactions
outcome: reported
```

Lens: interactions. I checked the pairs of decisions that act on the same state, key, ordering or invariant.

**Pairs checked**
- D1 idle and replace exit × D4 five-second polling × D2 cookie token: broken. See F1.
- D1 machine-wide server × D4 `/` redirect to "the hub `lym view open` named": broken for a second `open`. See F5.
- D3 registry-only hubs × D4 hub in every URL × D12 `lym board open`: broken. See F2.
- D1 server spawn environment × D9 actions "carrying no strand name": broken. See F3.
- D2 CSP with no inline style × D4 tile placement × D7 progress bars × D13 charts: broken. See F4.
- D12 goldmark renderer × D13 R5 × D15 part order: broken. See F6.
- D10 H1 links × D15 part 1, before the Runs layout exists: broken (LOW). See F7.
- D6 local slot holders × D6 farm active runs, the same run listed twice: unclear. See F8.
- D10 autonomy switch × reed's autonomy buttons on `beam.autonomy`: weak. See F9.
- D5 inbox count × D10 H5 × D11 A1/A2 split: held. All three name the operator-settled count from `stopclass`.
- D6 24-hour window × tier-run records kept 14 days: held.
- D7 farm `expected_seconds` × D8 listener state record as the source: held.
- D8 throttle switch, machine-wide per farm machine, × D8 "for the page's hub": held. The row shows shared state, and the verb is the same.
- D9 child processes × D12 in-process board writes: held. They are disjoint write sets, and the board keeps its own lock.
- D12 removal of the board server × D1 lifecycle moved machine-wide: held. Removing the runproc role is a plan detail.
- D14 dev reload × D2 CSP: held, if the reload goes through htmx (for example an `HX-Refresh` answer) and not an inline script.
- D2 Origin check on POST × htmx same-origin POSTs: held.
- Acceptance criteria × decisions: every D id is covered. The D1 idle criterion holds if timing is injected, and the D12 registration criterion holds.

**Findings**

F1, MEDIUM, D1 × D2 × D4: a deploy leaves every open tab dead.
- On a binary replacement the D1 server exits, and only `lym view open` starts a new one.
- The new server draws a new token. The tab's cookie holds the old one, so even after a restart every five-second poll is refused.
- The record says nothing about this for an open page, and the view is meant to be live.
- It needs a decided path. Options: keep the token across restarts (persist it in the state file and reuse it), and let the failed poll trigger a restart through a launcher, or show a "reopen" line.

F2, MEDIUM, D3 × D4 × D12: a hub missing from the machine record cannot be opened.
- D3 lists only hubs whose creel daemon recorded them.
- D4 routes only `/h/<shortname>` of the machine record.
- `lym view open`, and after D12 `lym board open`, run from a hub with no record entry would name a hub the server cannot route.
- Today `lym board open` works without creel, so D12 regresses it.
- The record should say that `open` registers or passes its own hub's path, or that the server takes the cwd hub D1's `open` resolves as an extra entry.

F3, MEDIUM, D1 × D9: verbs run by the view may act under a strand's identity.
- The server is spawned by `lym view open` from whatever shell ran it, possibly an orch or other strand pane, and D9's children inherit the server's environment.
- So a verb such as `lym loom decision add` or `circling accept` may carry that strand's identity and lym's session variables, not the operator's.
- That breaks D9's "the actions are the operator's own, carrying no strand name".
- The record should require the server, or its spawn, to drop the session and strand environment that lym owns before running children. The `setAutonomy` model passes an explicit `env`.

F4, MEDIUM, D2 × D4, D7, D13: the CSP blocks the obvious way to place tiles and size bars.
- D2 bans inline style.
- D4's tile column, row, width and height, D7's bar fraction and D13's chart geometry are naturally inline `style` attributes, such as `grid-column` or a `width:%`, and a CSP without `'unsafe-inline'` for style blocks those attributes.
- The record should decide the mechanism. Options: bars and charts as SVG geometry attributes, which the CSP allows; tile placement through generated classes in a served stylesheet, or SVG-free CSS via per-tile rules in a served CSS route.
- Otherwise the frame and D7 cannot render as specified.

F5, LOW, D1 × D4: "the hub `lym view open` named" is ambiguous on a shared server.
- With one machine-wide server, several `open` calls from different hubs name different hubs.
- The launcher's `/auth` redirect should carry the hub, so `/` falls back to the first live hub only. As written, D4 implies server-global state.

F6, MEDIUM, D12 × D13 × D15: the part order puts R5 before its renderer.
- D13's R5 renders markdown "through D12's renderer".
- D15 lands Runs as part 2 and the Board layout of D12 as part 3.
- So part 2 needs goldmark and the renderer that D12 introduces.
- Fix: move the markdown renderer and its dependency into part 1 or 2, or into a decision of its own that part 2 carries.

F7, LOW, D10 × D15: dead links in part 1.
- H1's counts link to "the run list filtered to that state", the Runs layout of part 2.
- In part 1 alone those links lead nowhere.
- Fix: state that H1 links land with part 2, or link to the `hubs` panel until then.

F8, LOW, D6: a farm run may be listed twice.
- If a farm attempt also holds a local gate slot, as throttled farm leases do with a local slot, it shows once from the slot holders and once from the listener's active runs.
- The record should state how a run is de-duplicated, for example by the holder's marker, worktree and tier.
- My read of `internal/gatecli/farmattempt.go` did not settle whether a local slot is held.

F9, LOW, D10: the view's autonomy write bypasses reed's lock.
- D10 writes `beam.autonomy` with a bare `lym config beam --set`.
- Reed's buttons go through `setAutonomy`, which takes the autonomy buttons' lock and skips a write of the level already set.
- So two writers on one key use different paths, and a click in the view and a click on the bar at the same moment are not serialized by that lock.
- Fix: route through the same toggle path, or state that config's own write lock is enough.

One note outside my lens: D10 writes the prime's `shuttle.tenting`, but `shuttle` is a per-worktree module, while the header promises the hub's tenting. This is for the existing-paths lens.

Tool calls:
- `grep` of `internal/gatecli/farmattempt.go` for gateslot acquisition and of `board.html` for inline style, to settle F8 (whether a farm run holds a local slot). My context lacked how farm attempts use the pool; the result was inconclusive.
