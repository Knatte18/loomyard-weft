---
dispositions:
  - id: F1
    disposition: fixed
---

# Fixer-report, round 3

## Changes

F1, commits 2f817e61b and 45d90ed11:

- `internal/shuttleengine/rundir.go`: added the exported `RunDirRoot`, a wrapper of `runDirRoot`.
- `internal/shuttleengine/claudeengine/transcriptread.go`: `addAccountConfigDirs` now calls the new `addRecordedConfigDirs`.
  It loads the shuttle config, lists the run directories under `RunDirRoot(cfg, c.dirs.Anchor)`, and adds the `config_dir` each `account.json` records.
  A missing root is silent, and any other read failure is logged at Warn and skipped.
  The `knownConfigDirs` and `addAccountConfigDirs` comments name the source.
- `internal/shuttleengine/claudeengine/transcriptread_test.go`: a `TestLocateSessions` row whose machine file holds no retired keys.
  Its run directory holds an `account.json` naming `HOME/.claude-work`, and the row expects that directory's session.
- `internal/shuttleengine/claudeengine/doc.go` and `accountconfig.go`: comments brought up to the new source, from the self-check below.
- `_lym/landing/summary.md`: the design bullet now says the search reads each kept run directory's `account.json`; `lym loom validate-description` passes.

The `fix` key's unverified fact holds.
`fabricengine.ConfigDirs` sets `Anchor` to `l.AnchorPath()`, and `hubgeom` sets the reed geometry's `AnchorPath` from the same call (`hubgeom.go:113,170`).
Standalone wiring passes `res.StateDir` as both and no Board, so it never reaches the new code.

A gate finding then flagged four comment lines that wrapped mid-sentence or ran to 120 characters.
They are split one sentence per line in `doc.go` and `transcriptread.go`, in a third commit.

Red-check: with the `addRecordedConfigDirs` call removed, `TestLocateSessions/a_kept_run_directory's_recorded_config_directory_is_searched_when_the_machine_file_holds_no_retired_keys` failed through `lym gate test --tier 0` with `LocateSessions() ids = []; want ["w.jsonl"]`.
The call was restored, and the tier 0 run of `internal/shuttleengine` and `internal/shuttleengine/claudeengine` then passed.

## Self-check

- fix-code-correctness, LOW: stale "first three kinds" in the `knownConfigDirs` comment. Fixed as proposed.
- fix-code-correctness, LOW: `addRecordedConfigDirs` reloads the shuttle config and re-reads the run directories on each `knownConfigDirs` call. Disputed, `every fix worse`.
- fix-consistency, LOW: same stale "first three kinds". Merged with the first finding, fixed.
- fix-consistency, MEDIUM: `doc.go` says the transcript reader works "with no run and no shuttle config" and omits the new source. Fixed as proposed.
- fix-consistency, LOW: the `retiredAccountConfigDirs` comment does not say the list is gone once unset. Fixed as proposed.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

- Self-check finding of fix-code-correctness, LOW, repeated work per call. Ground: `every fix worse`.
  Evidence: `internal/shuttleengine/claudeengine/claudeengine.go:40-47`.
  The `Claude` type documents that it is shared across concurrent runs and holds no state beyond its settle fields and name-read sets.
  Caching the loaded config or the recorded directories on it adds mutable state whose staleness would hide a newly kept run directory.
  The other sources of `knownConfigDirs` already reread their files on every call.

## Deferred

Nothing deferred.

## Rulings

No ruling reached me.
