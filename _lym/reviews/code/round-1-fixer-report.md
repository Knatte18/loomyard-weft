---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The refusal sits in launchStrandLocked on the payload about to be typed, not in revivalLine: the strand's name and GUID from reed.json reach the typed line too (internal/reedengine/spawn.go composes them into the prelude and the script path), which a check of the stored line alone misses, and a check in revivalLine would also refuse a multi-line stored command that runs safely from the launch script."
  - id: F2
    disposition: fixed-differently
    reason: "RevivalWrap takes the filter as proposed, but SetRevival loses its filter parameter instead of every caller passing nil, since no production caller would set it."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "The reviveFilter field is gone with the F2 change; the one remaining field, reviveRewrite, carries a comment that says nil keeps the line."
  - id: F7
    disposition: fixed
---

## Changes

Commit `b43e03810` (F1, F2, F4, F5, F6):

- **F1, fixed differently.**
  `launchStrandLocked` refuses a payload holding a control character before it sends any key, and the error names its way forward.
  The proposed check in `revivalLine` was not made, for the reason in the frontmatter.
  The refusal also covers a fresh launch whose script write fails and whose line holds a newline or tab.
  Read for the unverified fact: `claudeengine`'s lines hold no tab or newline, and `codexengine` escapes both inside its TOML settings.
- **F2, fixed differently.**
  `RevivalWrap` takes the filter and applies it to the unwrapped line.
  `SetRevival` takes the one rewrite, and the callers in `reedcli`, `areacli` and `battencli` are updated.
  `wire.go` keeps its line count.
- **F4.** `revivalLine` returns an empty or lone `exit` line before tenter is looked up or checked.
- **F5.**
  `TestStrandOps_RealTmux` and `TestAddStrand_IfAbsent_RelaunchesAShellOnlyPane` assert that the launch script holds the rewrite's line.
  The wiring of `SetRevival` in the three callers stays unpinned by any test.
- **F6, fixed differently.** The field and its comment are replaced as part of F2.

Commit `adea79a9c` (F7): the sole-parsers bullet joins its clauses with a semicolon.

Gate: tier0 passed for `reedengine`, `shuttleengine`, `reedcli`, `areacli` and `battencli`; the two tier2 tests above passed.

Red checks, each with the covered code broken and then restored:

- `TestLaunchStrandLocked_WriteFailureSendsTheFullLine`, guard disabled: failed on both unsafe cases, no error and keys sent.
- `TestRevivalLine/TheFilterReadsTheLineInsideTheStoredWrap`, filter disabled: failed, the line kept `--remote-control`.
- `TestRevivalLine/ALineThatStartsNothingNeedsNoStart`, early return removed: failed with the refused start.
- `TestRevivalCmd/Rewritten` and `/ARewriteErrorReplaysNothing`, rewrite skipped: failed.
- Both tier2 assertions, the two replay paths launching the stored command directly: failed, the script lacked the rewrite's line.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

## Deferred

## Rulings
