# Rewrite the closed area records for Landlock ABI 9

`closed-area-on-landlock-abi9` · Note · enhancement, docs

Depends on: [`landlock-abi9-kernel-study`](design-landlock-abi9-kernel-study.md)

## Operator decision (2026-11-30)

The closed area is built on Landlock ABI 9, whose `LANDLOCK_ACCESS_FS_RESOLVE_UNIX` restricts connects to pathname UNIX sockets by path, instead of the seccomp user-notification connect filter the records of `area-seccomp-core` and `area-creel-identity` build on ABI 8.
Every machine that runs an area needs a kernel with ABI 9; the operator takes that requirement to IT for OSL-1046.
Cross-hub creel to trusted hubs only, as today, and the Slack relay across machines stay required.

## Idea

Once the kernel study lands, rewrite the P7 records (motif) for ABI 9: drop the connect filter and the supervisor's connect decision, shrink the creel identity work that existed because `SO_PEERCRED` named the supervisor, keep the supervisor for the Slack relay, memory caps and host exits, and raise `lym area start`'s kernel check to ABI 9.
P7 stays parked until the operator takes it up.
