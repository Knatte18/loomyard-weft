# Test runs write hundreds of dash core dumps a day

`tests-dump-core-files` · Note · bug, gate, testkit

## Seen

`coredumpctl list --since -24h` on Neve (2026-11-29) shows 480 core dumps of `/usr/bin/dash` in 24 hours, 27 in the last hour, about 23 KB each.
The stack is `__kill` from dash, so a test's shell script kills itself or is killed with a core-dumping signal (SIGQUIT or SIGABRT).
Each dump runs `systemd-coredump` and KDE's crash handler: 16 `drkonqi-coredump-launcher` processes hang since boot,
and the journal logs `drkonqi-coredump-launcher.socket: Too many incoming connections (16), dropping connection`.

## Idea

Find the tests whose shell children die by a core-dumping signal and make them use SIGTERM or SIGKILL,
or set `RLIMIT_CORE` to 0 for test children (`ulimit -c 0` in the gate's run environment).
