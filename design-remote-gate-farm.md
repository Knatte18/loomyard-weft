# Gate runs on a LAN machine: Septim takes gate slots through a farm server in WSL2

`remote-gate-farm` · Task · sketch, gate, process, hibernate, slack · starting · Worktree-Create

Decision record: [Sketch](decision-remote-gate-farm.md)

## Seen

Gate queues on Neve hold landings back: two slots, load near 30 to 40 on 12 cores, tier1 verifies past their 30-minute budget.
The operator's desktop Septim (Ryzen 7 9800X3D, water-cooled, Windows 11 with WSL2 installed, on cable) sits idle on the home LAN (Wi-Fi 6).
The study `docs/research/gate/septim-farm-study.md` sizes the work.
The measurement `docs/research/gate/septim-gate-measure.md` finds it worth building, with WSL2 on NAT networking:
in `mirrored` mode a connect to a closed localhost port hangs to its timeout instead of being refused, so tier1 cold took 725 s with 108 tests failed on timeouts; `nat` refuses at once.
The bench `docs/research/gate/septim-gate-bench.md` ran tier1 warm in 69 s on all cores and 82 s on four, tier2 warm in 58 s;
one package sets each tier's wall time (`internal/fabricengine`, `internal/loomcli`), so two four-core slots fit on Septim.
The tree transfer took 1.5 s.

## Idea

The agents stay on the hub's machine (Neve for loomyard, OSL-1046 for work hubs); only Septim's processing power is used, for gate tier runs.

- One gate slot pool spans both machines, and each machine has its own slot count (operator, 2026-11-29):
  Septim more (two four-core slots from the bench), the caller's machine fewer (perhaps 1 to 2), since its agents and the operator's desktop need CPU there.
- A gate call goes where it is expected to finish first, from each machine's gate history for that tier plus the wait in its queue (operator, 2026-11-29):
  waiting for a Septim slot can beat a slower local run.
  Every tier may go to Septim, `tier0` included: the tree is sent anyway.
- A gate call sends the worktree, uncommitted edits included, from the hub's machine into a RAM disk (tmpfs) inside Septim's WSL2,
  runs the tier there, streams the `go-json` results back so the caller sees the same report as a local run, and deletes the tree when the run ends.
  No git checkout is made on Septim.
- The build cache is kept in RAM inside WSL2 between runs, so warm runs stay fast.
  A build cache on WSL2's own disk is allowed only if a measurement shows a RAM cache is not enough (operator, 2026-11-28); it stays inside WSL2 like everything else.
- When the farm is down the gate runs on the caller's own slots.

## Farm server in WSL2 (operator, 2026-11-29)

- The operator starts a farm server inside Septim's WSL2 by hand, from a Windows desktop shortcut that runs `wsl -d Ubuntu -- <farm server>`.
  The farm is up exactly while the server runs and is connected; otherwise it is down.
  No sleep, Windows update or desktop-use detection is built.
- The server dials out to the caller and holds that connection, so the caller never connects into Septim:
  WSL2 on NAT reaches out without a portproxy, a firewall rule or an address that changes at each start.
  Gate runs travel over that held connection.
- Everything is Linux and Go, so tests start the server and the caller on one machine and connect them there; only the Windows shortcut is untested.
- Windows holds only `.wslconfig` (`networkingMode=nat`, `vmIdleTimeout=-1`) and the shortcut. No program runs on Windows.
- Slack's Socket Mode is an outbound websocket, so the Slack relay can run inside WSL2 too, if the farm needs it.

## One mode for every hub (operator, 2026-11-28)

- Only the mode above is built, for loomyard and work hubs alike; a mode with the code checked out on Septim's disk is not built.
- A hub opts in; a hub that does not never sends a gate run to Septim.
- Built first for loomyard from Neve alone (operator, 2026-11-29).
  Work hubs from OSL-1046 come later: only while OSL-1046 is on the home LAN, and only once the employer has approved work code on Septim.

## Bounds (operator, 2026-11-28 and 2026-11-29)

- Only over a closed network; the operator confirmed the network is closed.
- Each hub's tree is sent from its own machine: work code from OSL-1046, which alone reaches the work repository.
- Septim never reaches the work network: the caller sends everything a run needs.
  The work hubs use NuGet packages only OSL-1046 can fetch, so OSL-1046 sends them;
  they may be kept inside WSL2 between runs, on its own disk too, as long as they never leave WSL2 or reach the network.
- The guarantee that matters is that the material never leaks out: everything stays inside Septim's WSL2.
  What stays inside WSL2 is safe, the RAM build cache included, and Windows paging or hibernating WSL's memory is acceptable.
  The design must ensure nothing of the code leaves WSL2: no crash dumps or logs written to the Windows side (such as `%Temp%\wsl-crashes`),
  no swap file on the Windows side (`swap=0`), no telemetry sent off it, no network reach from a tier run beyond the caller,
  and no Windows drive mounted or Windows program started from a run (`[automount] enabled=false`, `[interop] enabled=false`).
  The study's table "What can stay on Septim" lists each place code can linger.

## What lym must change

The study's section "The LoomYard side" holds the detail; in short:

- Septim runs only the tier's rendered commands; the caller keeps scope, the counter, records, the failure report and the fixer.
- The stray-file check, child cleanup and the CPU, memory and process guards run on Septim.
- Output comes back in frames ending in a result message; a stream with no result message is no verdict, and the tier reruns locally once.
- A farm with another Go version, tool floor or protocol version counts as down.
- Run records and `gate status` name the host the tier ran on.

## Open

- Not yet measured: concurrent runs on Septim, a night left idle.
- The toolchain (Go, .NET SDK) is installed by hand today; whether the caller provisions it is not decided.
- Whether the employer allows work code on Septim at all.
