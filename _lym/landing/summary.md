# Report why tmux-tier tests fail on Septim's farm

Adds `docs/research/gate/septim-farm-tmux-tier-2026-12-02.md`, a diagnosis of the bulk tier2 failures the Septim farm trial saw.
It changes no code.

## Findings

Two variables missing from a farm run's environment cause the failures:

- **No `SHELL`.** The caller sends no entry its own session holds, and the runner sets none.
  tmux then starts each session's first pane with the run user's login shell, `/usr/sbin/nologin`.
  The pane exits, the session ends, and reed's server exits with it.
- **No UTF-8 locale.** Without `LANG` or `LC_*`, tmux writes a tab in `-F` output as `_`.
  Reed's pane listings are tab-separated, so titles and commands misparse, and name repair sees every title as drifted.

The runner's namespaces, masks, seccomp filter and drop to `lymfarm-run` play no part.
On Septim, single real-tmux tests failed the same way as `lymfarm-run` with no sandbox at all.
Under the farm's real runner they passed once `SHELL` and `LANG=C.UTF-8` were set:
`TestEnsureShellWindow_RealTmux` went from 8 of 8 subtests failing to 8 of 8 passing,
and `TestRepairNames_OnRealPanes` from 9 of 10 failing to 10 of 10 passing.
The kernel's fatal-signal lines come from tests that signal processes on purpose, and none of the reproductions logged one.

## Design decisions

- The report proposes the fix without making it:
  the runner adds `SHELL=/bin/sh` and `LANG=C.UTF-8` to its base environment,
  and `TestRunnerMode` pins both.
- Each run of a test on Septim started one test, and twelve ran in all.
  No whole package ran, so whether the two variables clear every failure of the trial is left for the fix to prove.

## Merge danger

**Door:** two-way
**Blast radius:** docs
