# Gate runs on a LAN machine: Septim takes gate slots through a lym service in WSL2

`remote-gate-farm` · Note · feature, gate, process, hibernate, slack

## Seen

Gate queues on Neve hold landings back: two slots, load near 30 to 40 on 12 cores, tier1 verifies past their 30-minute budget.
The operator's desktop Septim (Ryzen 7 9800X3D, water-cooled, Windows 11 with WSL2 installed, on cable) sits idle on the home LAN (Wi-Fi 6).
The study `docs/research/gate/septim-farm-study.md` sizes the work and recommends a hand measurement first.

## Idea

The agents stay on the hub's machine (Neve for loomyard, OSL-1046 for work hubs); only Septim's processing power is used, for gate tier runs.

- Septim runs a `lym` gate service inside WSL2 (Linux), started at Windows boot and reachable over SSH on the LAN.
- One gate slot pool spans both machines, and each machine has its own slot count (operator, 2026-11-29):
  Septim more (perhaps 3 to 4, set from the bench), the caller's machine fewer (perhaps 1 to 2), since its agents and the operator's desktop need CPU there.
- A gate call goes where it is expected to finish first, from each machine's gate history for that tier plus the wait in its queue (operator, 2026-11-29):
  waiting for a Septim slot can beat a slower local run.
  Every tier may go to Septim, `tier0` included: the tree is sent anyway, and its transfer took 1.7 s in the first Septim measurement.
- A gate call sends the worktree, uncommitted edits included, from the hub's machine into a RAM disk (tmpfs) inside Septim's WSL2,
  runs the tier there, streams the `go-json` results back so the caller sees the same report as a local run, and deletes the tree when the run ends.
  No git checkout is made on Septim.
- The build cache is kept in RAM inside WSL2 between runs, so warm runs stay fast.
  A build cache on WSL2's own disk is allowed only if the measurement shows a RAM cache is not enough (operator, 2026-11-28); it stays inside WSL2 like everything else.
- When Septim is down or asleep the gate falls back to local slots.

## One mode for every hub (operator, 2026-11-28)

- Only the mode above is built, for loomyard and work hubs alike; a mode with the code checked out on Septim's disk is not built.
  If it works for loomyard on Neve, it serves OSL-1046 the same way.
- A hub opts in; a hub that does not never sends a gate run to Septim.

## Bounds (operator, 2026-11-28)

- Only over a closed network; the operator confirmed the network is closed.
- Each hub's tree is sent from its own machine: work code from OSL-1046, which alone reaches the work repository.
- The guarantee that matters is that the material never leaks out: everything stays inside Septim's WSL2.
  What stays inside WSL2 is safe, the RAM build cache included, and Windows paging or hibernating WSL's memory is acceptable.
  The design must ensure nothing of the code leaves WSL2: no crash dumps or logs written to the Windows side (such as `%Temp%\wsl-crashes`),
  no telemetry sent off it, no network reach from a tier run beyond the caller, and no Windows drive mounted or Windows program started from a run.
- Windows itself is not a lym target: the service runs only inside WSL2.
  A separate Windows host program, below, is not lym and carries no lym code.

## Windows host program (operator, 2026-11-29)

Septim lost SSH reach and test speed to WSL2 networking by hand:
in `mirrored` mode a connect to a closed localhost port hangs to its timeout instead of being refused,
so tier1 cold took 725 s with 108 tests failed on timeouts.
`nat` mode refuses at once (2 ms), but WSL2 then gets a new address at each start, and the LAN reaches SSH only through a `netsh interface portproxy` rule to that address.

- A Go program of its own, outside lym, runs on Windows as a server-like farm server that the operator starts by hand (operator, 2026-11-29).
  The farm is up exactly while the server runs and answers; otherwise it is down and every gate run stays on the caller. No sleep, Windows update or desktop-use detection is built.
- It starts WSL2 and keeps it running, keeps `networkingMode=nat`, and rewrites the portproxy and firewall rule for port 2222 to WSL2's current address after every start.
- It listens for requests, and talks with Neve and OSL-1046 through the Slack relay lym already has.

## Open

- Measure first: the same tier1 and tier2 runs on Septim's WSL2 and on Neve, cold and warm, with a night left idle.
- Whether OSL-1046 reaches Septim on the LAN, and what its Cortex XDR does to the transfer.
- OSL-1046 is Ubuntu, so the work hubs' C# projects already build and test on Linux and should do so in WSL2. Septim never reaches the work network (operator, 2026-11-29): the caller sends everything a run needs, restored NuGet packages included. The work hubs use NuGet packages only OSL-1046 can fetch, so OSL-1046 sends them; they may be kept inside WSL2 between runs, on its own disk too, as long as they never leave WSL2 or reach the network (operator, 2026-11-29). The toolchain (Go, .NET SDK) is installed by hand today; the caller should provision it too, so Septim needs no manual install. Open: whether the employer allows work code on Septim at all.
