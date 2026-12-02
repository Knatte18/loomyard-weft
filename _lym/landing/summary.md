# Report why real-tmux tests fail on Septim's farm

Adds `docs/research/gate/septim-farm-tmux-tier-2026-12-02.md` and indexes it in `docs/research/README.md`.
No code changes.

The farm trial saw real-tmux tests fail in bulk on Septim and pass on Neve.
The report traces the failures of the three tests it ran to two variables a farm run's environment lacks,
not to the runner's namespaces or seccomp filter:

- **No `SHELL`.**
  The run user `lymfarm-run` has `/usr/sbin/nologin` as its login shell, so tmux starts each session's first pane with it.
  The pane exits at once and the session ends with it.
- **No UTF-8 locale.**
  tmux writes a tab in `-F` output as `_`, so reed's tab-separated pane listings misparse
  and name repair sees every pane title as drifted.

The evidence is the runs of single tests on Septim over SSH, tabulated in the report, with the environment each one held.
Two tests fail as `lymfarm-run` with no namespace, mask or filter at all.
Each of the three failing tests passes under the full runner once it gets the variables it needs.
The report also explains why the kernel's `potentially unexpected fatal signal` lines are not evidence of a sandbox kill:
Septim logs every fatal signal, and some tests send them on purpose.

The report proposes the fix and leaves it for a later change:
set `SHELL=/bin/sh` and `LANG=C.UTF-8` in the runner's base environment in `internal/farmserve/runner.go`,
and pin both in `TestRunnerMode`'s `ACommandGetsTheRunsEnvironmentOverTheSentOne`.

## To check by hand

- The report's headline says the two variables cause the failures and the sandbox does not.
  The run table supports that for the three tests run,
  but no whole package ran and `TestRunnerMode` and `TestSmokeStatusStrandAcrossDriverSeeds` were not run,
  so check the headline's wording against the report's "What was not covered" section.
- The idle `reedengine.test` of the trial is not explained: the report says what held it was not found.
- The proposed fix is untested.
  Its proof is one tier2 run of `./internal/reedengine` on the farm once it lands.

## Merge danger

**Door:** two-way
**Blast radius:** docs
