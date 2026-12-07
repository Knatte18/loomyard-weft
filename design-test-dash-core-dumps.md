# Shells killed in runs leave core dumps the desktop crash handler processes

`test-dash-core-dumps` · Note · bug, gate

## What was seen (2026-12-07)

On Neve, `coredumpctl list --since -3h` held 65 core dumps of `/usr/bin/dash`, SIGSEGV and SIGABRT in pairs,
while lym runs and their gate calls ran; KDE's crash handler (`drkonqi-coredump-launcher`, 16 processes at once)
and systemd-coredump processed each one, at a load average of 55 on 12 cores.

## Idea

Find which test or lym path kills a shell with SIGSEGV or SIGABRT, and run test children with core dumps off
(`RLIMIT_CORE` 0), so a deliberate kill leaves no core for the desktop's crash handler to process.
