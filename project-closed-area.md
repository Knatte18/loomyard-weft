# P7 A closed area per hub: one Landlock ABI 9 domain, its supervisor outside

Rendered 2026-11-30 16:46 UTC; every age below is as of then.
Under: [Board](README.md).

[`closed-area`](design-closed-area.md) · Age 4d · Owner `neve`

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

## Parked

Not to be released or worked yet (operator, 2026-11-26).
Before any task, the operator boots a kernel with Landlock ABI 9 on Neve and runs the probe `docs/research/platform/landlock-resolve-unix-probe/main.go` there;
the build starts only once it passes (D14 step 1).
Its tasks stay draft until the operator takes it up again.
The closed area is built last of all, with no other run in flight (operator, 2026-11-26);
this holds for every member, area-creel-identity included, though it has no blocker on the board.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Draft (4)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | `draft` **creel across an area: the creel root, the inside test, the area registry and the hub directory** | [`area-creel-identity`](design-area-creel-identity.md)<br>[Sketch](decision-area-creel-identity.md) | darn · solid |  |  | 4d<br>0m | creel, cwd, pattern |
| T14 | `draft` **Stage 1 of the closed area: supervisor, Landlock ABI 9 ruleset and socket grants, attach client and the in-area engines, token and relay** | [`area-seccomp-core`](design-area-seccomp-core.md)<br>[Sketch](decision-area-seccomp-core.md) | tapestry · solid | T7 |  | 4d<br>0m | reed, shuttle, claude, codex, creel, dobby, slack, process, cwd, git, cli, docs, pattern, batten |
| T15 | `draft` **The closed area's AppArmor fallback barrier, built only when the OSL-1046 probe fails** | [`area-apparmor-barrier`](design-area-apparmor-barrier.md)<br>[Sketch](decision-area-apparmor-barrier.md) | darn · solid | T14 |  | 4d<br>4d | process |
| T16 | `draft` **Stage 2 of the closed area: window, hibernate and deploy as supervisor verbs, and lym ide refused inside** | [`area-host-exits`](design-area-host-exits.md)<br>[Sketch](decision-area-host-exits.md) | darn · solid | T15 |  | 4d<br>1d | termwindow, hibernate, batten, ide, deploy, reed |

## Sketches (1)

| # | Prio | Note | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| S1 |  | **Rewrite the closed area records for Landlock ABI 9** | [`closed-area-on-landlock-abi9`](design-closed-area-on-landlock-abi9.md)<br>[Sketch](decision-closed-area-on-landlock-abi9.md) | 6h<br>9m | docs |
