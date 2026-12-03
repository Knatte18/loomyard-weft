# Gate findings do not say tests ran on a farm host, so a cold fixer cannot reproduce farm-only failures

`gate-findings-name-farm-host` · Note · bug, gate, farm, loom

Imported from [issue #385](https://github.com/Knatte18/loomyard/issues/385).

## What happened

Darn-Write's verify gate ran `lym gate test --wait --gate darn-write --stop-on-fail`, and the tier ran on a farm host. Several tests failed there, and the cold fixer could not reproduce them with per-package runs. Its reply:

```
All three failed on the farm host, whose run directory is `/srv/lf/...` as uid 999.
Run on this machine, `lym gate test ./internal/farmserve` and `lym gate test ./internal/gatecli` pass in full.
```

The three were `TestRunnerNamespacesAndMounts`, `TestRunnerMode/.../TheProcessCap` and `TestFarmRunGetsTheModulesItLacks/AModuleTheCallerCannotGetRunsTheTierHere`. The failures spent gate attempts and fixer spawns on the way to a `blocked` halt.

## Why it is abnormal

The `gate test:` lines of the failing run's log, and the findings handed to the fixer, show no line saying the tier ran on a farm or on which host. The fixer inferred it from `/srv/lf/` paths inside test output. Its reproductions then passed on a different machine and environment from the one that judged the code.

## What to do

- Name the host that ran each tier in the `gate test:` summary and failure report, so the gate findings carry it.
- Give the way to repeat a run on that host (`--host farm`) in the findings, or have the gate's run of the failed tests alone and the fixer's reproduction use the same host.
- Make lym's own farm tests pass, or skip with a stated reason, when the suite itself runs inside a farm run.

Provenance: task slug `farm-language-seam`, note `loom-halt.md`.
