## Goal

```markdown
## From note `gate-runs-at-low-priority`

### Seen

On Neve (2026-11-29) the operator's typing lags everywhere, Chrome included: keys hang, then appear all at once.
CPU pressure stood at `some avg10=68` with 22 to 48 runnable tasks on 12 cores, and every gate test process (`gatecli.test` and others) ran at nice 0,
the same priority as kwin, Chrome and the user-space key remapper `xremap`, which relays every keyboard and mouse event through uinput.
When test processes saturate the CPU, the remapper's event loop waits its turn, so input arrives in bursts.

### Idea

Start every gate tier run, and the test binaries it spawns, at a low priority: `nice` 10 or more, or a systemd scope with a low `CPUWeight`.
Interactive programs then win the CPU at once, while gate throughput on an otherwise idle machine is unchanged.
Agent sessions and lym daemons keep normal priority.

## From note `tests-dump-core-files`

### Seen

`coredumpctl list --since -24h` on Neve (2026-11-29) shows 480 core dumps of `/usr/bin/dash` in 24 hours, 27 in the last hour, about 23 KB each.
The stack is `__kill` from dash, so a test's shell script kills itself or is killed with a core-dumping signal (SIGQUIT or SIGABRT).
Each dump runs `systemd-coredump` and KDE's crash handler: 16 `drkonqi-coredump-launcher` processes hang since boot,
and the journal logs `drkonqi-coredump-launcher.socket: Too many incoming connections (16), dropping connection`.

### Idea

Find the tests whose shell children die by a core-dumping signal and make them use SIGTERM or SIGKILL,
or set `RLIMIT_CORE` to 0 for test children (`ulimit -c 0` in the gate's run environment).

```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - nice-does-not-cross-cgroups (class design, severity BLOCKING, open in rounds 1)
  - prebuild-and-golist-normal-priority (class scope, severity MEDIUM, open in rounds 1)
  - priority-test-cannot-fail (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
