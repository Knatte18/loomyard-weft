# P7 A closed area per hub: one Landlock ABI 9 domain, its supervisor outside

Rendered 2026-12-05 14:42 UTC; every age below is as of then.
Under: [Board](README.md).

[`closed-area`](design-closed-area.md) · Age 9d · Owner `neve`

Groups the parts of the closed area: area-creel-identity, area-seccomp-core and area-host-exits.

## Design

The stored decision record is the design: `lym board get closed-area --record`.
Each hub's area is one Landlock ABI 9 domain around its tmux server and every process under it (D1).
Its socket grants on `LANDLOCK_ACCESS_FS_RESOLVE_UNIX` are its connect barrier (D5, D6);
a static seccomp filter keeps every area process in its scope and decides no connect (D4).
A supervisor outside the area boots it and serves the host exits as fixed verbs (D3, D9, D12, D13).
Every machine that runs an area needs Linux 7.1 or later, and no barrier is built for a lower ABI (D15).

## Parts

The parts follow D14's build order:

- area-creel-identity: D8, with the pieces of D3 and D6 it rests on, landed before the area's boot.
- area-seccomp-core: Stage 1, D1 to D7, D9 to D12, D16 and D17.
- area-host-exits: Stage 2, D13, after the operator's stop of D14 step 3.

## Landlock proven outside lym first (operator, 2026-12-05)

Lym is to get the closed area, but no more area code goes into lym until we know in full how Landlock behaves.
That overview comes from small standalone test binaries, each run in its own folder or repository outside every hub:
landlock-trial-binaries holds them.
area-host-exits and every later area task wait for its report, and a difference it shows from the decision record goes to the operator first.
The closed area is built last of all, with no other run in flight (operator, 2026-11-26).

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **The area closes descriptors it does not pass in before it restricts itself, and turns Go telemetry off** | [`area-restrict-hygiene`](design-area-restrict-hygiene.md) | darn · light | Code-Burler-Review | neve | `B [2]` | 3h<br>11m | process, shuttle |
| T16 | **Stage 2 of the closed area: window, hibernate and deploy as supervisor verbs, and lym ide refused inside** | [`area-host-exits`](design-area-host-exits.md)<br>[Sketch](decision-area-host-exits.md) | darn · solid | Darn-Write | neve | `B [2]` | 9d<br>4h | termwindow, hibernate, batten, ide, deploy, reed, claude, shuttle |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T28 | **machinecost: measure the cost of a Landlock ruleset per process start and file access** | [`machinecost-landlock-cost`](design-machinecost-landlock-cost.md) | darn · research |  | 1 |  | 3d<br>11m | tools |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Inside an area, three relay starts skip the creel daemon start** | [`area-relay-daemon-start`](design-area-relay-daemon-start.md) | darn · light | T12 |  |  | 4h<br>2h | slack, creel, orch, dobby |
