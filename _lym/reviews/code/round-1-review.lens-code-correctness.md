```yaml
lens: code-correctness
outcome: reported
```

I reviewed the diff through the code-correctness lens. I ran one concrete case through each function and branch the diff adds or changes. Nothing came out BLOCKING or MEDIUM; there are two LOW findings and one NIT.

**Functions and branches, with the case run**

- `startCreelForAreaRelay` (`internal/slackcli/wiring.go`):
  - **Outside an area, or `processInsideArea` fails:** it returns the error, or nil when outside. `starter.insideArea` in `EnsureRelay` already reads `Self()` the same way, so this adds no new failure mode. On a platform other than Linux, `Self()` returns false with no error, so it does nothing. Correct.
  - **Inside an area, daemon down:** `StartHubDaemon` → `Reach` → `connect` dials and is refused, then spawns. The spawn passes `RefuseSpawnOutsideArea` because the caller is inside the area. It dials again and returns the connection, which `Reach` closes. Correct.
  - **Inside an area, spawn fails or no daemon comes up:** the error is wrapped with `%w` and `slack start`, `slack away` and the toggle return it before touching the relay. No state is left half-done. Correct.
  - **Inside an area, no orch has its button on:** this is not correct (finding 1).
- `StartHubDaemon` (`internal/creelcli/goclient.go`):
  - **A location that is nil or outside a hub:** `newGoClient` refuses it. Correct.
  - **The empty claim:** the daemon never reads it. `serve` meets EOF in `readLine`, and `fail` writes to a closed connection and ignores the write error. `resolve` and the identity checks never run. Correct.
- `Client.Reach` (`internal/creelengine/client.go`):
  - **A socket that some listener holds:** it returns nil with no handshake, so nothing confirms which hub answered. The effect is small, but the doc comments claim more (finding 2).
  - **A close error:** it is returned. Correct.
- `strandName` (`internal/areacli/area_test.go`):
  - **Empty output:** `Split` gives `[""]` and `lines[0]` is in range; the call fails through the unmarshal error. Correct.
  - **Log lines before the JSON line:** it takes the last line. Correct.
- **The bind probe on `replacement.sock`, and the creel directory's bind and write probes:** the probe's `net.Listen` followed by `Close` unlinks the socket (`probe_linux_test.go:93-96`). So a granted bind of `probe.sock` leaves nothing behind for the later "no socket after start" check. Correct.
- **`creelDir` read before `area stop`:** it reads the same path the later check uses. Correct.
- **`lym config gate` run from a pane:** the exit code is checked, but the quoting changed (finding 3).
- **`gitIdentity` and the credential helper line** (`helper =\"...`): git's config parser accepts both. Correct.
- **`file.Write` granted the bare origins:** this is a fixture value with no code path to judge. Correct.

**Findings**

1. **LOW, design.** `internal/slackcli/wiring.go:164-167`, `startCreelForAreaRelay` inside `c.ensure`.
   - Summary: the daemon start runs before `EnsureRelay`'s own judgement, so inside an area `lym slack start` and `lym slack away` start a creel daemon even when that judgement starts no relay. When no orch has its button on, `away` is documented to set the presence with no relay. It now fails outright if the daemon cannot come up, and an unneeded daemon is spawned.
   - Evidence: `internal/slackcli/cli.go:664` calls `c.ensure` before any button check, and the `away` Long text says "With no button on, it sets the presence without a relay". `EnsureRelay`'s doc in `internal/slackengine/start.go` says it starts nothing while no button is on.
2. **LOW, consistency.** `internal/creelengine/client.go` (`Reach`) and `internal/creelcli/goclient.go` (`StartHubDaemon`).
   - Summary: both doc comments say the hub's daemon is made to "answer". `Reach` only completes a connect on the socket path and never reads a response, so it skips the hub check that the client's calls make on the response's hub path. A listener on that path that never serves, or that serves another hub, passes. The docs should say "accepts a connection", or `Reach` should run a real check.
   - Evidence: `client.go` `connect` returns on the first successful `DialSocket`, and `Reach` closes the connection at once. The file header of `client.go` says the client "checks which hub answers"; `daemon.write` at `server.go:335-340` stamps `HubPath` into each response.
3. **NIT, design.** `internal/areacli/area_test.go:801-802`, the gate config set from a pane.
   - Summary: the stem path inside the YAML command string lost the single quotes that wrapped it in the old `sh '&lt;stem&gt;.sh'`. A rig base path with a space would split the command. The current temp paths carry none.
   - Evidence: the diff hunk at `area_test.go:797-806`.

**Tool calls**

- One Bash call read the probe helper's `bind` case and `wantProbe` in `internal/areacli/probe_linux_test.go` and `area_test.go`. My context lacked whether a granted bind leaves a socket behind that would break the later "no socket after start" check.

I created no throwaway repositories.
