---
round: 2
focus:
  - "Every place a recipe row starts an agent session: does the spec it builds set `RowName` to the row's name? Check `internal/landingshed/prsession.go` `sessionSpec`, `internal/mergeresolve/spec.go` `buildConflictSpec` with its callers in `internal/landingshed` (Finalize, Parent-Align, Parent-Merge), and `internal/frictionengine/spec.go` `buildReflectionSpec` with its caller `reflectFriction` in `internal/loomcli/run.go`. Settle whether any other row-spawned session still records its role as its kind."
  - "`internal/shuttleengine/claudeengine`: does a test through `Prepare` pin that a spec with both `RowName` and `Role` set yields a status line command carrying `--kind` with the row name, without a per-helper test of `sessionKind` repeating branches the `Prepare` and `OpenLaunch` tests already hold?"
  - "`_lym/landing/summary.md`: does its list of sessions that fill the row name, and its list of sessions that keep their role names, match the spawn sites the diff leaves with an empty `RowName`?"
---

Round 1 found the row name unset at three spawn sites, a redundant helper test, and a missing `Root-Cause:` trailer.
The first two entries target the fix for the first and third of those; the third checks the change description against the final diff.
