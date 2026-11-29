# Gate test runs at low CPU priority so the desktop stays responsive

`gate-runs-at-low-priority` · Note · enhancement, gate, process

## Seen

On Neve (2026-11-29) the operator's typing lags everywhere, Chrome included: keys hang, then appear all at once.
CPU pressure stood at `some avg10=68` with 22 to 48 runnable tasks on 12 cores, and every gate test process (`gatecli.test` and others) ran at nice 0,
the same priority as kwin, Chrome and the user-space key remapper `xremap`, which relays every keyboard and mouse event through uinput.
When test processes saturate the CPU, the remapper's event loop waits its turn, so input arrives in bursts.

## Idea

Start every gate tier run, and the test binaries it spawns, at a low priority: `nice` 10 or more, or a systemd scope with a low `CPUWeight`.
Interactive programs then win the CPU at once, while gate throughput on an otherwise idle machine is unchanged.
Agent sessions and lym daemons keep normal priority.
