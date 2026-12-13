# Refuse inside a tent at inline reed builders no broker request covers

A process inside a tent cannot reach reed's tmux server.
Verbs that take their reed access through `shuttleengines.Access` already use the strand broker there.
Several callers still built an in-process reed engine of their own, and from a tent they failed late, on the socket grant the tent refuses.
These callers now refuse with the usual host-shell way forward
(`ErrNoBrokerRequest`: "… reaches reed's tmux server; run the verb from a host shell, outside the tent").
Two of them nest that message inside their own, which ends on a different way forward:
`lym batten cancel` says to fix the cause and run the cancel again,
and the Slack pane check says to wait until the hub's strands can be read or the strand ends, then run the verb again.
Outside a tent they behave as before.

- **One builder.** `shuttleengines.InProcessReed(cfg, geometry, what)` builds the in-process reed engine outside a tent and refuses inside one.
  `lym area boot-session`, tender's shuttle pair, the pair teardown's reed engine, the adopt check's prime reed,
  the spawn order's worktree revival, reedcli's `wireLocation` (and so `reedcli.DownWorktree`) and batten's arm build through it.
- **Tender.** `HubDeps` returns the prime's refusal instead of logging it and going on as if the prime had no sessions.
  A tented `lym tender status`, `pause`, `resume`, `revive` or `reap` refuses.
- **Batten's arm.** Its repeated "load reed config, resolve geometry, build engine" sequences are one `taskReed` helper in `internal/battencli/wire.go`.
- **Direct tent checks.** These check the tent mark themselves:
  - `lym beam start` refuses before the hub reconcile, and `lym beam stop --all` before it starts the detached stop.
  - The pair teardown's session end and cancel refuse before they end any process.
  - `lym batten cancel` refuses at its probe of the pair's session, before it records its intent.
  - `orchcli.BeamUp` and `orchcli.BeamDown` go through a new `wireHostCLI`, which refuses before wiring.
    This covers their callers in batten cancel, loom's pawl wiring, `lym beam` and adopt.
  - `creelcli.HubStrands` refuses, which covers the Slack pane check.
  - `lym loom run`'s pre-run refuses.
- **Docs.** Package docs and `docs/overview.md` say what refuses inside a tent.
  `PATTERN-strand-broker` states which callers build through `InProcessReed` and which check the tent mark themselves.

The driver-busy refusal builders move from `internal/pairteardown/teardown.go` to a new `busy.go`,
and the file-length ratchet drops its `teardown.go` entry and lowers the one for `wire.go`.

## Design decisions

- Loom's `wire` still builds the in-process reed engine and runner inside a tent, and only `lym loom run` refuses.
  Routed verbs such as `start` and `resume` are armed through `wire` and branch on the tent mark after arming,
  so a refusal in `wire` itself would break them.
  Building the engine touches no socket.
- `orchcli.wireCLI` keeps building its in-process reed inside a tent too,
  since `lym orch status` and `stop` call it and then replace the access with the broker's.
  The refusal sits in the exported entry points that had no broker path.
- The other callers that still use `reedengine.New` (`burlercli`, `webstercli`, `orchroute`, reedcli's list,
  place-window and watchdog) are unchanged.

## To check by hand

- No test drives any of the changed call sites from a tented process.
  `TestInProcessReed` holds only the builder's refusal and its message.
- `lym beam stop --all` refusing to its caller, not only inside the detached stop: `stopAll` in `internal/beamcli/hubstop.go`.
- Pair teardown refusing before any side effect: `EndForCancel` in `internal/pairteardown/cancel.go`
  and `EndSession` in `internal/pairteardown/teardown.go`.
- The `InProcessReed` rule in `pattern/PATTERN-strand-broker.md` agreeing with the callers that still use `reedengine.New`.
  No test holds which builder a caller uses.
- Tender's `HubDeps` returning the prime's tent refusal rather than swallowing it: `internal/tendercli/deps.go`.

## Merge danger

**Door:** two-way
**Blast radius:** reed
