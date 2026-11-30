# A closed area per hub: one Landlock ABI 9 domain, its supervisor outside

`closed-area` · Project · feature, creel, cwd, reed, shuttle, claude, codex, dobby, slack, process, git, cli, docs, pattern, termwindow, hibernate, batten, ide, deploy

Decision record: [Sketch](decision-closed-area.md)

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
