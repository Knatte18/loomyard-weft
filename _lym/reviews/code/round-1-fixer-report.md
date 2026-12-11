---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The guard runs find itself (`find / -prune -user \"$uid\"`) instead of `command -v find`, and only when there is a path to judge. `command -v` only looks find up, so it misses a find whose exec is denied, which the finding's premise names. An unconditional guard would also refuse the checks with no guarded paths (codeRunConfinement and revivalLine in internal/shuttleengine/tenter.go), which walk nothing."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The set-up is named as proposed, but the walk was re-timed and the figures replaced. The original altered script was not available, so its routing could not be shown. The docs now give 0.14 to 0.17 s instead of 0.4 to 0.7 s."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

## Changes

- **F1** (`internal/tenting/tenting.go`): `probeScript` ends with status 1 and a reason when it has a path to judge and `find` cannot run with the uid.
  The `probeScript` and `Check` docs say so.
  No test was added, since the finding is no coverage gap.
  A temporary, uncommitted test showed that with no `find` on PATH a check with a guarded path matches `ErrRefused`, and a check with none passes.
- **F2** (`internal/tenting/probe_test.go`): added a second deep directory whose file is 0o444, with its content and mode checked after the probe.
- **F3** (`docs/research/llm-code-run-unconfined.md`, `docs/research/README.md`, `_lym/landing/summary.md`): the set-up is named.
  The summary also says how the timed script differed from `probeScript` and gives the routing counts.
  The re-timing ran through a temporary test in `internal/tenting`, since removed, on a copy of `~/.claude/plugins`:
  8,820 entries to `writes` and 9 to `opens` in 11 batches, 0.14 to 0.17 s over five runs;
  read-only, 8,829 to `opens` in 10 batches, 125 and 127 s over two runs.
  The probe commit's message still holds the earlier 0.41 to 0.72 s, and the difference was not investigated.
- **F4** (`_lym/landing/summary.md`): the early-stop sentence now describes one batch.
- **F5** (`internal/tenting/tenting.go`): both docs state when a changed mode is restored.
- **F6** (`internal/tenting/probe_test.go`): the deep-path rows are built on Linux alone.
  The narrowed check is recorded as a `Loosened-Check` trailer in a commit of its own.

Red checks of `TestConfinement_CheckProbesWrites` (tier 1):

- With the `opens` route of `beneath` replaced by `true`, the test failed: the directory with the 0o444 file was missing from `Writable`.
- With the `writes` route replaced by `true`, the test failed: the directory with the writable file was missing.

Both breaks were restored, and `git diff` was empty afterwards.

## Self-check

- fix-code-correctness, LOW, `Check` doc omits the unrun-walk failure: fixed.
- fix-code-consistency, LOW, the same `Check` doc omission: fixed (merged with the one above).
- fix-code-consistency, LOW, the summary's test bullet describes the old test: fixed.
- fix-proposal, LOW, "none reads a mode another has changed" no longer holds after a killed check: fixed.
- fix-proposal, note outside its lens on the `Check` doc omission: fixed (merged with the first).

## Disputed

## Deferred

## Rulings
