# Decide Neve fallback -p after the tier2 parallelism bench

`neve-gate-paral-150fed-decisions` · Note · feature

Depends on: [`neve-gate-parallelism-bench`](design-neve-gate-parallelism-bench.md)

Report: `docs/research/neve-gate-parallelism-bench.md`.

Three whole-tree `tier2` calls on Neve with `--host local`, under seven other runs:
`-p=4` took 559 s, `-p=6` 519 s and `-p=8` 441 s, for 1,276, 1,425 and 1,448 s of test-binary CPU.

Findings that ask for a decision:

- `-p=8` cut wall time by 21 %, but its one call failed `internal/creelcli`'s `TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker` on a 3 s creel socket answer window under a load average of 83.
  Decide whether to repeat the `-p=8` call to see if the failure recurs,
  or to widen that 3 s window and then raise Neve's fallback `-p` and `GOMAXPROCS` to 8.
- `-p=6` saved 7 % on one call, within what load alone could move; the report recommends no change for it alone.
- `TestTypingLag` failed at every setting: the reed server's status-format lines hold no `#()` job.
  The finalize key skips it; decide whether it needs its own fix.
