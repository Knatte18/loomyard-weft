---
verdict: APPROVED
---

The diff makes the change the board entry asks for, and neither the three lenses nor the handler found a defect.
`lym gate test` on the five changed packages ran tier0 only: 5602 passed, 0 failed, 21 skipped.

## Focus questions

- **Leftover references.** A search of the worktree for every removed name finds none in code, tests, docs or rule files.
- **`restartAfterLoginFailure` and the engine's renewal.**
  The function's body is unchanged, and `retryAPIError` still calls it.
  `RenewLogin` keeps its decisions; it lost only the argument that chose whether an expiry was recorded.
  `RenewDueLogins`, the renewal lock and the back-off are untouched.
- **Deleted tests.**
  Every removed row drove a removed path.
  The API-error death, the died judge and the renewal after a failed login keep their rows.
  The re-read under the renewal lock moved to a row of `TestClaude_RenewLogin`.
  No remaining test asserts less than its name says.
- **`bouncerdied.go` and `multillm.go`.**
  The never-started, plain-death and API-error branches are unchanged.
- **Docs and comments.** The changed ones describe the code as it is.
- **`wait.go`, `run.go` and `accountrelaunch.go`.**
  No removed field, parameter or branch has a caller left.
  `finalize` still reports no cause for a run its own stop ended.

## Rejected

- `docs/research/claude/token-refresh-margin-2026-12-11.md` still names `loginrestart.go` as a renewer: the report records the code at its commit, and the change does not act on the study, so `PATTERN-research-preamble` asks for no edit.
- The `two-way` door, although `login-held.json` loses `expiresAt`: the key was optional, a reader of either version accepts a record without it, and a revert undoes the change.
- The blast radius `shuttleengine`, although `shedadapters` changes too: the line holds one word, and the `shedadapters` edit only drops branches on a cause `shuttleengine` no longer sets.
- The `Loosened-Check:` trailers give no measured figure: each names the deleted code its rows drove, which the diff shows, so there is nothing to measure.
