```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths — the code paths that already read or write what the record's decisions change.

**Findings**

1. **BLOCKING — D13 against D7: the `window` verb's placement child cannot run under D7, and it writes under the hub.**
   - `kwinplace.Spawn` starts the host `lym reed place-window --hub <hubPath> ...` with `cmd.Dir = hubPath`.
   - It registers the child through `runproc.Register(fabriclayout.RunProcDir(hubPath), ...)`. The window-watch spawn in the same file registers under `runproc.HubOwner` in the same directory.
   - D7 refuses every host lym verb whose cwd or `--hub` flag is under an area hub. Its exempt list has no `lym reed place-window`, so the child the supervisor starts for D13 refuses at the root pre-run.
   - Spawn's run-process records are host writes under the agent-written hub root. They are made through plain paths, outside D3's `openat2` rule and with no decision naming the file.
   - The record is silent on both. D13 should name the placement child as exempt from D7, or have the supervisor run it with no hub cwd and no hub records. It should also say where its run-process record goes, or that it has none.
   - Evidence: `internal/kwinplace/child.go`, `Spawn` and the window-watch spawn above it.

2. **LOW — D8 and Notes, the move across a deploy: today only the socket keeps a hub to one daemon.**
   - `removeStale` in `internal/creelengine/server.go` dials the socket path to learn whether a daemon answers. No daemon lock exists.
   - After the move, a new client finds no socket under the creel root and starts a second daemon while the old one still listens at the old path.
   - The daemon's binary-replaced poll (`pollInterval`, `Replaced`) already ends the old daemon after a deploy. The note "must keep one creel daemon per hub" names no mechanism, and a plan writer may invent a lock.
   - Fix: the note should name the binary-replaced poll as what retires the old daemon, and bound the overlap to one poll interval.

3. **LOW — D8: two existing readers derive the creel socket from the process's own temp root.**
   - `internal/hubgeom/slackgeom.go` calls `CreelGeometry(hubPath, "")`. `internal/creelcli/hubsverb.go` (`lym creel hubs`, `daemon_answers`) calls `CreelGeometry(entry.HubPath, root.Path())`.
   - Inside an area the temp root is the area root, so both would misread.
   - D8's general rule covers them: inside an area every socket path comes from the host-written records. No change is needed beyond the plan following that rule.

**Paths traced**

- D8, stale-socket removal (`removeStale`: `Lstat`, dial, `Remove`) in the area hub's own creel socket directory: survives. D6 grants making and removing a socket there, and the socket was made inside.
- D8, socket uniqueness at the daemon's start: breaks for the move window only; healed by the binary-replaced poll (finding 2).
- D8, the daemon's hub record write at startup and on each sender-resolving request (`hubRecord`): survives. D8 skips the in-area daemon's record write in general terms.
- D8, `CreelGeometry` callers (`creelcli/cli.go`, `goclient.go`, `hubdirectory.go`, `hubsverb.go`, `hubgeom/slackgeom.go`): survive under D8's records-only rule inside an area; host-side they derive the new path (finding 3).
- D6 and D8, `Root.Sweep`: survives. It removes only entries carrying `runPrefix`, so the unprefixed `creel/` directory stays, and inside an area it sweeps the area root.
- D6 and D8, the in-area default temp root being the area root: survives. D8 takes the hub's own socket path from its registry entry, not from `lymtemp`.
- D13, the `window` verb's Konsole child `lym reed attach`: survives, since D7 exempts it.
- D13, the `place-window` child and the window-watch registration: break (finding 1).
- D3 and D7, host reed paths that use the tmux `-L` label: survive. D7 refuses them for an area hub, and attach derives the socket from the area root.
- D9, `CapProcessMemory` and `RunMemoryCapped` callers inside an area: survive. D9 routes every caller through the verb.

**Tool calls**

1. Grepped for users of `CreelGeometry` and `SocketName` and for matchers on the `creel-` name. My context had only the subagent's summary, not every derivation site.
2. Grepped `lymtemp` for sweep and remove, creel for stale-socket removal, and creel for a daemon lock. Needed to see what removes or guards the socket that D8 moves.
3. Read `removeStale` in `server.go`, the geometry lines in `slackgeom.go` and `hubsverb.go`, and `lymtemp.go`'s removal. Needed to check whether the daemon's single instance rests on the socket and how the slack and hubs paths derive it.
4. Read `kwinplace.Spawn` and the window-watch spawn, `Sweep`'s prefix test and the binary-replaced poll. Needed to check D13's placement child against D7, and the sweep and poll behaviour behind findings 1 and 2.
