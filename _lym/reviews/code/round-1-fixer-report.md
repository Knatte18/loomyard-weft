---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed unfiltered `list-sessions -F '#{status} #{session_name}'` listing would also re-pin a session an operator tmux config created with its own status count (overlay.go:184-185), and a status filter of only on/off would pin an empty or unexpected value. The re-pin lists through `listSessionsArgv(runtime.GOOS, ...)`, reed's own session filter, and acts only on a numeric status other than one line per format."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

# Code review round 1, fixer-report

## Changes

- **F1** (fixed differently), commits `6e19ed218`, `d429d16b8` and `79b3add47`.
  `repinStaleBindingsLocked` in `internal/reedengine/bindings.go` now calls the new `repinSessionLineCountsLocked` after the global format pins.
  That function lists reed's sessions with `listSessionsArgv(runtime.GOOS, "#{status}\t#{session_name}")`.
  For each session whose status is a number other than `len(statusFormats)`, it issues `set-option -t =<name>: status 4`.
  A failed listing or pin is a `logger.Warn`, and the function goes on.
  The proposal differed in two ways, both raised by the self-check:
  it listed every session unfiltered, and it skipped only `on` and `off`.
  The bindings.go file header, the function's doc and `withOpLock`'s doc (`lock.go`) name the re-pin.
  The `## Merge danger` paragraph of `_lym/landing/summary.md` no longer claims that the old bar lasts only until the first op.
  New subtest `TestBindingsBuildStamp/StaleRepinSetsTheLineCountOfSessionsPinnedToAnotherCount`:
  the fake answers a listing with sessions at `3`, `4`, `on`, `off` and an empty status.
  The subtest asserts the listing argv carries reed's session filter, and that the one pin is `set-option -t "=older build:" status 4`.
  Red-checked twice. With the `repinSessionLineCountsLocked` call removed, it failed with `status line count pins = []`.
  With the listing unfiltered and the numeric check replaced by an on/off check, it failed on both the listing argv and an extra pin of the empty-status session.
  The `#{status}` format's expansion to the session's option value is tmux's option lookup in formats.
  No real-tmux test drives the stale re-pin, since tier2 test binaries carry no VCS stamp, so `repinStaleBindingsLocked` returns before it reads anything.
- **F4** (fixed), commit `6e19ed218`, the same group as F1 since both change `_lym/landing/summary.md`.
  After the revert sentence, the Merge danger section now says this:
  an older build's boot or attach leaves the fourth status line in place, so a session still at four lines shows the action row twice until that build boots or attaches it.
  The `**Door:**` and `**Blast radius:**` lines are unchanged, and `lym loom validate-description` passes.
- **F3** (fixed), commit `713f04078`.
  `docs/overview.md`'s slack entry now describes one button per `beam.autonomy` level after the `auto` label, the current level lit, and a click that sets that level through `lym config beam`.
- **F2** (fixed), commit `1b812faea`.
  I recorded the four recordings again with `lym gate test --tier 2 --host local ./internal/testkit/tmuxrec -- -run TestRecordings_RealTmux -tmuxrec.write <.scratch dir>`, and the run passed.
  The checked-in files were brought to the new output with Edit, and `diff` shows each one byte-identical to it.
  The source date now reads 2026-12-11, `<`/`>` are escaped as the recorder writes them, and the timestamps, ages and pane commands are the new run's.
  The tier0 tests of `internal/testkit/tmuxrec` and of the packages that replay the recordings pass:
  `internal/battencli`, `internal/creelcli`, `internal/landingshed` and `internal/loomcli`.
  The summary's Tests bullet now says the recordings were recorded again, and its design decision "The recordings were edited, not recorded again." is removed.

Gate: `lym gate test ./internal/reedengine` passes after the last change.

## Self-check

- fix-code-correctness, LOW: the line-count filter pinned any non-`on`/`off` value, including an empty one. Fixed with my own change: only a numeric status is re-pinned (`strconv.Atoi`), and the test gained an empty-status row.
- fix-code-consistency, LOW: `withOpLock`'s doc (`lock.go`) still named only the navigation bindings. Fixed: it now names the status bar re-pin as well.
- fix-proposal, MEDIUM: the unfiltered listing would re-pin sessions an operator tmux config created. Fixed as the lens proposed: the listing goes through `listSessionsArgv`, the test asserts the filtered argv, and the summary says "every reed session".

## Disputed

None.

## Deferred

None.

## Rulings

None.
