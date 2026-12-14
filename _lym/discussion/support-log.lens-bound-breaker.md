```yaml
lens: bound-breaker
outcome: reported
```

Lens: bound-breaker. I attacked the record's bounds, guarantees and claims about existing code, and built a counterexample for each claim I could break.

**Findings**

1. **BLOCKING, D10 (tenting switch).** The write D10 names is always refused.
   - Evidence: `shuttle.tenting` is classed `CategoryConfinement`.
   - `configengine` refuses such a key in any local override with the message `key "tenting" is confinement and cannot be set in a local override`.
   - Its way forward is `lym config shuttle --layer default --set tenting=<value>` from the hub's prime (`internal/configengine/layers.go`, `defaultLayerWayForward`; `configengine/doc.go`: "A CategoryConfinement key is therefore set only in the hub's default layer").
   - So `lym config shuttle --set` in the prime always fails, and the switch can never flip.
   - D10 must name the `--layer default` write. That is also the hub-wide layer, so it really is "the hub's tenting", as the spec says. Then D9's table must allow that argument shape.
   - No acceptance bullet covers the tenting switch, so nothing would catch this.

2. **MEDIUM, D2 bound ("no other local user and no web page can").** Cookies are not isolated by port (RFC 6265 §8.5).
   - Counterexample: another local user, or any process, serves a page on `127.0.0.1:<other port>`. The operator's browser visits it, and the browser sends the hub view's `HttpOnly` cookie with every request to that host, whatever the port. That server reads the token and can then act as the operator.
   - `SameSite=Strict` does not help, because both origins are the same site.
   - The Origin check on POST does not help either, because the attacker replays the token from its own client and can set any Origin or none.
   - Today the board server keeps the token out of cookies, in the URL fragment and a bearer header, so this exposure is new.
   - Fix: give the bound in its true form, or pick a design that keeps the stated bound.
     - A cookie name tied to the port does not stop the leak.
     - Requiring a per-page token the server renders into the page as an `hx-headers` meta value does, since a header never leaks across ports the way a cookie does.

3. **MEDIUM, D2 against D4 and D7 (CSP with no inline style).** The decisions as written cannot render under the CSP D2 sets.
   - `style-src` without `'unsafe-inline'` blocks `style="..."` attributes as well as `<style>` elements.
   - Counterexample: D4's tile `{col: 8, row: 0, width: 4, height: 2}` needs its grid position, and D7's elapsed/expected bar and H4's account bars need a width. Both are the usual `style="grid-column:…"` or `style="width:62%"`, and the CSP blocks them.
   - The sketches' Go-drawn SVG with `<style>` blocks is blocked too.
   - D2 must name how data-driven geometry renders:
     - SVG presentation attributes (`width=`, `fill=`), which the CSP allows;
     - a stylesheet route the server generates per layout from the self origin;
     - or a CSP hash or nonce.
   - As it stands, the plan writer meets the conflict at implementation time.

4. **MEDIUM, D8 (farm switch "on again").** The farm switch has no record of the placement it should restore.
   - D8 writes `beam.gate_host` with both the switch and the picker. Switch off writes `local`, which erases the `auto` or `farm-first` value the picker held.
   - Counterexample: picker at `farm-first`, then switch off, so `gate_host: local`, then switch on. Nothing records `farm-first`.
   - "Redraws from the setting" also gives the picker no value to show while the key holds `local`.
   - The spec's "to the placement the picker shows" therefore has no state behind it.
   - D8 must say where the restore target lives, or that "on" always writes one fixed placement.

5. **MEDIUM, D6 (farm runs in flight, from the listener state record).** The record outlives its listener.
   - `farmlisten` says a listener drains, for example after a given-up forward, and a later gate call starts a new one. The record is mirrored to disk.
   - Counterexample: the listener dies, or the machine reboots, while `ActiveRuns` is non-empty. The record stays on disk, so `gate-runs` lists phantom farm runs in flight forever, and D7 draws them past expected in amber.
   - The slot holder has the same problem: its yaml is trusted only while its lock is held (`gateslot/pool.go` `Holder`).
   - D6 must state that an in-flight row is shown only while its owner is live: the holder's lock is held, and the listener is live by its lock or pid.

6. **LOW, D9 ("actions are the operator's own, carrying no strand name").** The children inherit whatever environment the server was started with.
   - D1 refuses only a run agent's session. An orch session that runs `lym view open` passes its environment to the detached server and then to every child verb.
   - I did not confirm which environment variables lym reads to name a strand: my grep found only `LYM_LOOM_TMUX`.
   - D9 should state that the child gets a scrubbed environment, without strand or session variables. Otherwise "no strand name" is unproven.

7. **LOW, D12 (removing `RoleBoardServer`).** A board server started by an older binary stays recorded under `HubOwner` with role `board-server`.
   - `runproc/end.go` matches records by role equality. Once the constant is gone, no sweep ends or prunes such a record.
   - It is harmless only if the old server exits on binary replacement first, which it does when it is running.
   - A record left by a crashed server lingers.
   - D12 should say how existing records of the removed role are handled (PATTERN-tolerant-records).

8. **LOW, D1 and D2 (deploy).** After a deploy the server exits on binary replacement, and nothing restarts it until `lym view open` runs again.
   - An open tab then fails every poll.
   - If the operator restarts with `lym view open`, the new server draws a new token, so the old tab's cookie is refused until the tab goes through the launcher again.
   - "Panels refreshing themselves live" fails silently across every deploy.
   - D1 should state what the open page shows when its server is gone or its token is stale, or name a restart path.

9. **LOW, D6 ("tier runs that ended in the last 24 hours").** `gateslot.RunRecord` also covers records that ran nothing.
   - `Carried` records took no slot and ran no command. `Build` records cover the build step. `BlockedBy` marks a tier a failed build kept from running.
   - Counterexample: a green-carried tier shows as an ended run with 0 s on its host.
   - D6 should say which records count as an ended tier run.

**Claims attacked**

- D1, single instance by lock with exit on replacement or idle: held. It is the board server's proven lifecycle.
- D1, refusal of a run agent's session: held as far as it goes; the orch case is finding 6.
- D2, Host, Origin, no-store and nosniff checks: held.
- D2, the "no other local user" bound: broken (finding 2).
- D2, CSP with no inline style: broken against D4 and D7 (finding 3).
- D2 and Constraints, htmx 2 meta config with `includeIndicatorStyles` and `allowEval`: held as stated. I did not attack the "from 1.x on" version claim further.
- D3, the registry lists only hubs whose creel daemon ran, checked against the Bolt shortname record: held, per the `hubregistry` doc.
- D3, actions on a run another machine owns are disabled: held.
- D4, shortname as the URL key: held. Shortnames are unique per machine in the record.
- D4, a layout validated on each request is refused with the key named: held.
- D6, slot holders as the source of in-flight runs: held, with the lock caveat in finding 5.
- D6, the listener record as a source of in-flight farm runs: broken by stale records (finding 5).
- D6, the 24-hour window over run records: partly broken, Carried and Build records (finding 9).
- D7, local expected time from "the same median the choice of machine reads": held.
  - `gateslot/chooser.go` takes the median of the host's latest 20 runs of the tier and gate key, falling back to the other host, then to the tier under every gate key.
  - A holder carries tier and gate key, so the figure can be computed.
- D7, the farm's expected time from `QueueHolder.ExpectedSeconds`, 0 when unknown: held.
- D8, the throttle verb with `--for`: held.
- D8, restoring placement when the farm switch turns on: broken (finding 4).
- D9, arguments checked against records and free text passed as one argument: held. Each verb keeps its own refusals, so a check-then-act race is harmless.
- D9, "no strand name": unproven (finding 6).
- D10, the autonomy switch through `lym config beam --set`: held. It is the same path as `setAutonomy`.
- D10, the tenting write: broken (finding 1).
- D12, `board.html`'s file mode outlives the server through `render.go`: held. It is in the grep of `board-data.js` writers.
- D12, removing the role: leaves records of an older binary behind (finding 7).
- D1 and D15, liveness across a deploy: weak (finding 8).

**Tool calls**

- grep of `gatecli/farmattempt.go` for local slot use, and of `farmchoice.go` for the median: my context did not show whether a farm run holds a local slot or where the expected time comes from.
- grep of `configengine` for `CategoryConfinement`, of the CLI packages for strand environment variables, and of `runproc` roles: my context lacked how confinement keys are written, how lym names a strand, and how a role is matched.
- read of `configengine/layers.go` around the confinement refusal, and grep of `gateslot` for the median: these confirmed the refusal of `tenting` and its way forward, and the chooser's median rule.
