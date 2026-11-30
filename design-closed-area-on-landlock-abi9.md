# Rewrite the closed area records for Landlock ABI 9

`closed-area-on-landlock-abi9` · Note · sketch, docs

Decision record: [Sketch](decision-closed-area-on-landlock-abi9.md)

## Operator decision (2026-11-30)

The closed area is built on Landlock ABI 9, whose `LANDLOCK_ACCESS_FS_RESOLVE_UNIX` restricts connects to pathname UNIX sockets by path, instead of the seccomp user-notification connect filter the records of `area-seccomp-core` and `area-creel-identity` build on ABI 8.
Every machine that runs an area needs a kernel with ABI 9.
No seccomp fallback for ABI 8 kernels is designed or built: the operator does not expect OSL-1046 to get an ABI 9 kernel in a time that matters, so the area targets machines that have one.
Cross-hub creel to trusted hubs only, as today, and the Slack relay across machines stay required.

## Study

The kernel study landed in `42dbd22ee`: `docs/research/platform/landlock-abi9-kernel-2026-11-30.md`.
Its section "What changes in the closed-area design" goes through the records decision by decision.
It is judged from the records and the kernel source, not measured: the probe's ABI 9 part waits for the kernel upgrade.

- Linux 7.1 is the first mainline release with ABI 9.
- The supervisor's connect decision, creel's move to `SCM_CREDENTIALS` and the AppArmor fallback fall away, so `area-apparmor-barrier` has nothing left to build.
- Grants are fixed when the area starts, which other hubs' creel sockets do not fit: each needs a directory holding only that socket, and a hub added or newly trusted later is reachable only after the area restarts.
- The inside test loses its seccomp half. The design must decide whether to keep a static `clone3` filter or change the test.

## Idea

Rewrite the P7 records (motif) for ABI 9: drop the connect filter and the supervisor's connect decision, shrink the creel identity work that existed because `SO_PEERCRED` named the supervisor, keep the supervisor for the Slack relay, memory caps and host exits, and raise `lym area start`'s kernel check to ABI 9.
P7 stays parked until the operator takes it up.
