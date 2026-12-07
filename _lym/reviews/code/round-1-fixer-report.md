---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "Both figures are taken and added. The binary of the 40 to 48 ms figure is not named: the decision record gives run, machine and date but no build, so the summary says the build was not recorded and that the old and new verb figures do not compare directly."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

## Changes

- F1: `pattern/PATTERN-lym-files.md` lists the cached status lines and describes the cache file as plain text with no lock.
  The two sentences about JSON and locks now speak of records, so they no longer cover the cache.
- F2: `_lym/landing/summary.md` holds the after figures, measured on Neve with a binary built from this branch under an empty home and state directory.
  The cached command took 3.2 ms per run and `strace` showed it starting only `sh` and `date`; the verb took 22.7 ms per run.
- F3: `cachedStatusLineCommand` is an if/else.
  The two literal expectations are updated, and so is the `HasSuffix` assertion in `TestOpenLaunch`, which the review did not name and the first gate run failed.
- F4: `RecordStatusLine` logs a failed cache write and returns the line.
- F5: `sweepStatusLineCaches` removes cache files older than the pruning age on each ledger stamp; the per-launch removal stays.
  The pruning subtest seeds an old orphan file and asserts its removal.
- F6: `docs/reference/claude-accounts.md` describes the cached status line.

Red check, with the sweep call removed and a `#` appended to the built command:
`TestClaude_RecordStatusLineStampsTheLedger/EntriesAndSamplesPastTheirAgeArePruned`, `TestOpenLaunch` and `TestPrepare_ExportsTheResolvedAccount` ran and failed on the orphan and command assertions.
Both breaks were restored and `git diff` was empty afterwards.

Last gate run: tier1 on `./internal/shuttleengine/claudeengine` and `./internal/lymdirs`, 1268 passed, 1 skipped, 0 failed.

The gate reported the untracked file `exec` (content `LYM-RAN cat2`) in the worktree root, there since before this session.
It was a shell redirect's output and no part of the change, so it is deleted.

## Self-check

- fix-consistency, LOW, package doc of `claudeengine` omits the sweep: fixed.
- fix-consistency, LOW, summary `## Tests` omits the orphan assertion: fixed.
- fix-affected-set, LOW, other lists of the account directory's contents omit the cached lines: fixed.
- fix-code-correctness: no findings.
- fix-proposal: no findings.

## Disputed

## Deferred

## Rulings
