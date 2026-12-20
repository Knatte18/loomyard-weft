# Start no farm server at machine start on a machine that serves no hub

`lym machine start` started the own-user farm server whenever own-user serving was on,
even on a machine that accepts no work from any peer.
A machine that only uses another machine's farm then ran the server's start probes,
and a failed one, such as the swap probe on a machine with a swap file, showed `farm_server` as `failed`.

The command now starts that server only when, in addition, an approved peer has a hub this machine accepts work for.
Otherwise it runs no farm probe and its result holds no `farm_server` entry.
The start of the peer service follows the same conditions as before.

## Design decisions

- What counts as serving is an accepted hub on an approved peer.
  The peer's own serving mode does not matter.
- The units and the state directory are resolved only for a process the machine is going to start,
  so a failure to resolve them is not reported for one it does not use.
- The message `lym peer start` prints for a server running outside its unit, `docs/gate-farm.md` and the command's help
  state the new condition.
  The help also drops the detail that each run is confined to a subordinate id with the home directory masked,
  to stay under its length limit.

## To check by hand

- `lym machine start` has not been run on a real machine that only uses a farm.
  It should report no `farm_server` entry there.
- Only `lym machine start` has the new condition.
  In `internal/peercli/start.go`, `keepAndStart` still keeps and starts the own-user server on a machine with no accepted hub,
  so `lym peer start` there still runs the swap probe and exits non-zero when it fails.
  The unit it enables also starts the server at every boot.
- `lym peer approve` starts no process.
  A machine without a usable unit that accepts its first hub therefore has no farm server
  until the next `lym machine start` or `lym peer start`.

## Merge danger

**Door:** two-way
**Blast radius:** machinecli
