---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

## Changes

- F1 (`d9f69b17d`): `cmd/lym/filelength_test.go` lowers the `internal/shuttleengine/run.go` entry to 1906, its `wc -l` count.
  Red-checked `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`:
  with one line added to `run.go` it failed with `1907 lines, past its ratchet entry of 1906`.
- F2 (`228797be5`): the preamble of `docs/research/bug-hunt-sessions.md` and its index entry in `docs/research/README.md` name four fixed faults and eight open.
- F3 (`0bd1ac998`, `346c1c7a5`): `relaunchForReprompt` writes the new strand through `updateRelaunchRecord`.
  Over a terminal record it removes the new strand and returns `endStoppedRelaunch(false)`.
  The test the fix key left unverified is `TestGate_RepromptToGoneStrand`, which gets one row, `a record a stop made terminal takes no new strand`.
  Red-checked with the `stopped` branch disabled: the row failed on `Wait() error: ... the provider never became ready`.
- `lym gate test --tier 0 ./internal/shuttleengine ./cmd/lym` passed after the last change: 2158 passed, 0 failed, 17 skipped.

## Self-check

- fix-code-correctness, LOW, the stopped row seeded a record with no output files, so removing the output did nothing: fixed.
- fix-code-correctness, LOW, the `handleGatedBoundary` comment omitted the stopped-record ending: fixed.
- fix-code-consistency, LOW, the same comment: fixed, merged with the line above.
- fix-proposal: no findings.

## Not covered by F3

All three lenses noted this outside their findings, and it follows from `internal/shuttleengine/stop.go`; no test was run for it.
`Run.Stop` and `recordStop` leave a record `running` when every output file exists.
A stop of a gated run in that state removes the strand without making the record terminal,
so a later failing re-prompt still resumes the session in a fresh strand.
F3 concerns a terminal record only, and this round changed nothing for the running case.

## Disputed

## Deferred

## Rulings
