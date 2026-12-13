# Refuse inside a tent at inline reed builders no broker request covers

A process inside a tent cannot reach reed's tmux server.
Verbs that take their reed access through `shuttleengines.Access` already use the strand broker there.
Several callers still built an in-process reed engine of their own, and from a tent they failed late, on the socket grant the tent refuses.
These callers now refuse up front with the usual host-shell way forward
(`ErrNoBrokerRequest`: "… reaches reed's tmux server; run the verb from a host shell, outside the tent").
Outside a tent nothing changes.

- **One builder.** `shuttleengines.InProcessReed(cfg, geometry, what)` builds the in-process reed engine outside a tent and refuses inside one.
  These sites now build through it:
  `lym area boot-session`, tender's shuttle pair, the pair teardown's reed engine (strand stops and session down),
  the adopt check's prime reed, the spawn order's worktree revival, reedcli's `wireLocation` (so `reedcli.DownWorktree`
  and `lym beam stop --all` refuse), and batten's arm.
- **Batten's arm.** Its five copies of "load reed config, resolve geometry, build engine" are now one `taskReed` helper in `internal/battencli/wire.go`.
  This shrinks the file below its file-length ratchet entry, and the entry is lowered to the new count.
- **Direct tent checks.** Three callers reach reed's server without building an engine through the new builder:
  - `orchcli.BeamUp` and `orchcli.BeamDown` go through a new `wireHostCLI`, which refuses before wiring.
    This covers their callers in batten cancel, loom's pawl wiring, `lym beam` and adopt.
  - `creelcli.HubStrands` refuses, which covers the Slack pane check.
  - `lym loom run`'s pre-run refuses.
- **Docs.** Each changed package's doc says what refuses inside a tent.
  `PATTERN-strand-broker` names `InProcessReed` under "Verbs with no request" and cites `TestInProcessReed` as the test that holds it.

## Design decisions

- Loom's `wire` still builds the in-process reed engine and runner inside a tent, and only `lym loom run` refuses.
  Inside a tent, every loom verb that is not lightweight is armed through `wire`, including the routed `start` and `resume`.
  Those verbs branch on the tent mark after arming.
  Building the engine touches no socket, and the in-process reed and runner are reached only by `loom run`'s pre-run and host-only paths.
  A refusal in `wire` itself would break the routed verbs.
- `orchcli.wireCLI` keeps building its in-process reed inside a tent too, since `lym orch status` and `stop` call it and then replace the access with the broker's.
  The refusal sits in the two exported entry points that had no broker path.
- Callers that are already routed (`burlercli`, `webstercli`, `orchroute`, reedcli's list, place-window and watchdog, creel's delivery) are unchanged.
  Each checks the tent mark itself, or runs only on the host.

## To check by hand

- No test drives any of the changed sites from a tented process.
  `TestInProcessReed` holds the builder's refusal and its message.
  Each call site's wiring was checked by reading it.

## Merge danger

**Door:** two-way
**Blast radius:** reed
