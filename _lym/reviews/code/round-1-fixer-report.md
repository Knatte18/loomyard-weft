---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

# Fixer report, round 1

## Changes

- **F1** (`64802ebb3`): every `testmain:` format string in `internal/testkit/testmain/gitentry.go` and `pushers.go` has its space again.
  The `aloneNotInDir` row of `TestCheckNewGitEntries` now holds the full `testmain: machine finding, this package is not failed for it:` opening.
- **F3** (`3af888e3b`): the parity check is now `TestServerEnviron_MatchesEveryEnginesScrub` in `internal/testkit/tmuxkit/serverenviron_test.go`.
  The `shuttleengines` test keeps the scrub and union checks as `TestEnvScrub_DropsTheConfigDirectoryAndUnionsEntries` and imports no tmux kit.
  The tier purity allowlist entry, the `PATTERN-test-isolation.md` pointer and the `ServerEnviron` doc comment follow.
  The facts the review left unverified hold:
  `logger.TraceIDEnv` and `pauserecord.RunProcessEnv` are exported, and the new file needs the allowlist entry.
  `_lym/landing/summary.md` has new reach figures for `fsx`, `lock` and `tmuxkit`, since `tmuxkit`'s test binary now links the engines.
  The `tmuxkit` and `shuttleengines` binaries were compared with `go list -deps -test` before and after,
  and the figures are the earlier ones adjusted by that difference, not a module-wide recount.
- **F4** (`4b044346d`): `PATTERN-leaf-packages.md` records the narrowed imports of `lymtemp` and `fswatch`.
- **F5** (not committed, under `_lym`): the summary reads `**Door:** one-way` and `**Blast radius:** gate`, and `lym loom validate-description` passes.

Red checks, each through `lym gate test --tier 0`:

- `TestCheckNewGitEntries`: with the space removed from the no-own-process line, the `EntrySeenWithNoOtherTestBinary...` row failed.
- `TestServerEnviron_MatchesEveryEnginesScrub`: with `CLAUDE_CONFIG_DIR` removed from `ServerEnviron`'s filter, it failed.
- `TestEnvScrub_DropsTheConfigDirectoryAndUnionsEntries`: with `claudeConfigDirEnv` removed from `ScrubbedEnv`, it failed.

The last `lym gate test --guards` over `testmain`, `tmuxkit`, `shuttleengines` and `cmd/lym` passed on the committed tree.

## Self-check

- fix-code-correctness: no findings.
  It noted the `shuttleengines` test had no red check; that check was run afterwards.
- fix-code-consistency: no findings.
- fix-proposal, LOW: F3 makes `tmuxkit`'s tests reach the engines and the summary did not say so.
  Fixed: a design decision in `_lym/landing/summary.md` records the trade.

## Disputed

None.

## Deferred

None.

## Rulings

None.
