# Study: which kernel brings Landlock ABI 9 and how Neve gets it

`landlock-abi9-kernel-study` · Task · research, docs · starting · Worktree-Create

## Why

The closed area (P7) is to be built on Landlock ABI 9 instead of a seccomp connect filter (operator decision, 2026-11-30).
ABI 9 adds `LANDLOCK_ACCESS_FS_RESOLVE_UNIX`, which restricts `connect()` and `sendmsg()` to pathname UNIX sockets by path; ABI 8, on Neve's kernel 7.0.0-31, does not (measured in `docs/research/platform/sandbox-without-new-kernel-2026-11-23.md`).
The operator will take the kernel requirement to IT for OSL-1046.

## What to find

1. The first mainline kernel release whose `include/uapi/linux/landlock.h` defines `LANDLOCK_ACCESS_FS_RESOLVE_UNIX` and whose Landlock ABI is 9, with the commit or tag that shows it.
2. Every way an Ubuntu machine gets that kernel: Ubuntu's own packages (HWE, a newer release), the mainline builds at kernel.ubuntu.com, and what each needs (root, Secure Boot signing, DKMS modules such as the GPU driver).
3. The steps the operator runs on Neve as root to install it and to roll back, written out in full.
4. What changes in P7's records if the connect filter goes: which decisions of `area-seccomp-core` and `area-creel-identity` fall away or shrink. Read the records with `lym board get <slug> --record`; change no board entry.

## Probe

Write one probe under `docs/research/platform/`, building on `seccomp-connect-probe/` and `same-uid-probe/`, that reports the running kernel's Landlock ABI and, where ABI 9 is present, restricts itself with `LANDLOCK_ACCESS_FS_RESOLVE_UNIX` granting only one test socket and then tries to connect to: the test socket, another hub's tmux socket, the session bus, and the SSH agent.
Run it once on Neve's current kernel, where it must report ABI 8 and say the check cannot run.
No other runs: the measurement on ABI 9 waits for the operator's kernel upgrade.

## Output

A dated report under `docs/research/platform/` with the findings, the install and rollback steps, and the probe's one run.
Runs no kernel install and changes nothing on the machine.
