# Report whole-tree tier2 on Neve at -p=4, 6 and 8

Adds `docs/research/neve-gate-parallelism-bench.md` and its entry in `docs/research/README.md`.
No code or config changes.

The report measures whether a higher `-p` and `GOMAXPROCS` shortens a whole-tree `tier2` call on Neve, which runs at `-p=4` and `GOMAXPROCS=4` when the farm is unreachable.
Three local calls ran one at a time at commit `b9ef024ac`, with `-p=N -cpu=N` after `--`, so the gate's config stayed as it is:

| Setting | Wall (s) | Test-binary CPU (s) | Processes | Failed tests |
| --- | --- | --- | --- | --- |
| `-p=4` | 559.3 | 1,275.9 | 131,255 | 1 |
| `-p=6` | 518.7 | 1,425.2 | 131,365 | 1 |
| `-p=8` | 440.9 | 1,447.7 | 131,375 | 2 |

Findings:

- `-p=8` cut wall time by 21 % for 13.5 % more test-binary CPU, about one more core on average.
- At `-p=8`, `internal/creelcli`'s `TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker` failed on a 3 s creel socket answer window under a load average of 83.
  It passed at the other two settings.
- `-p=6` saved 7 % on a single call, which load alone could move.
- `TestTypingLag` failed at every setting, so it has no bearing on the comparison.
- The effect on other work beside the call is not measured: the only signal is the load average, which counts the call itself.

The report recommends no change yet.
The next step is either to repeat the `-p=8` call, or to widen the failing 3 s window and then raise the fallback to `-p=8`.

## Design decisions

- `-cpu=N` sets `GOMAXPROCS` only inside the test binaries.
  `go vet` and the compiles keep `GOMAXPROCS=4` from the tier's env, and the report says so.
- `-cpu` also turns off the per-package cost ratchet, so no package ran twice.
  The `-p=4` call passed `-cpu=4` as well, so all three calls ran under the same rules.
- The study was meant to run when at most two other runs were in flight.
  The operator dropped that condition because the machine never got that quiet.
  Every call ran beside the same seven other runs, and the report gives the load during each call.
- No call was repeated.
  The `-p=8` failure is a result of the study, not noise to rerun away.

## Merge danger

**Door:** two-way
**Blast radius:** docs
