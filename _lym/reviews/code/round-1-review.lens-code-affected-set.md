```yaml
lens: code-affected-set
outcome: reported
```

Task: review the diff through the code-affected-set lens and list, for each change, what reads it, what asserts it and what describes it.

**Change → affected set (covered or not)**

1. **`boardengine.ErrPushDeferred` sentinel and the `afterOwnerPush` error wrapping it.** The rendered text is the same as before: the sentinel's text plus ": run `lym board sync`, then re-run the verb".
   - Producer: `pushOwnerCommit`. Its callers are the owner write (`ownerset.go:191`), `commitBoardWriteAndPush` (`registrysetter.go:187`, used by `RegisterMachine`) and `board.go:444`. All of them return the error with no re-format, so the sentinel reaches every caller. Covered.
   - Consumer: `battencli.passExitCode` (`drive.go:147`). Covered.
   - The board doc paragraph (`boardengine/doc.go:574-575`) and the `afterOwnerPush` doc are updated. Covered.
   - The `afterOwnerPush` table test asserts the wrap. Covered.
   - No other code matches the old string: a grep of internal/, cmd/, the specs and the stencils finds only comments and the new test constant. Covered.
2. **Exit code `PassExitBoardPushDeferred` (83).**
   - Producer: `passExitCode`, whose doc is updated. Covered.
   - Consumers: `passExited`'s no-failure case and owe-catch-up list (`passes.go:604`, `:633`) and `firstPassExited` (`starts.go:753`). Covered.
   - Docs: the geometry.go constant docs, `PassExitCatchUpRefused`'s "every failure but…" sentence, and `dobbyengine/doc.go:141`, `:819`. Covered.
   - Tests: `TestPassExitCode` doc and row. Covered.
   - **Not covered:** the doc of the `catchUpRefusal` type, `internal/battencli/catchup.go:31-32`, still says a pass exits with "one code on this refusal for an unreachable origin and another for any other cause". It also says dobby "reads neither" as a failing pass. There are now three codes: 80, 83 and 81.
   - No markdown doc, stencil or spec outside `_lym` and research lists the pass exit codes. Nothing to update.
3. **`Deps.SyncBoard` seam.** The only production `Deps` builder is `beamcli/dobbydeps.go:477`, which sets it to `boardengine.SpawnSync(boardDir)`, the same board dir the catch-up registers on. Test harnesses leave it nil; the new test sets it. Covered.
4. **`StartState.BoardSynced` key (`board_synced`, omitempty).**
   - Writers: `syncBoardForStart`; it is cleared through `StartState{}` resets and the emptiness check in `updateStart`. Covered.
   - Reader: `view.go:220` reads only `Refusal`, `AccountWait` and `NextTry`, so a record that holds only `BoardSynced` shows nothing in status. That is acceptable.
   - Under PATTERN-tolerant-records, the write goes through `UpdateState`, which uses `internal/state`. Covered.
5. **`passExited` doc line** (`passes.go:585`). Covered.
6. **Line-limit commit.**
   - The functions moved to `worktreegone.go` are byte-identical to the base `loop.go` (diffed). Covered.
   - The `state` import was moved with them. Covered.
   - `dobbydeps.go` at 1303 lines equals its ratchet entry (`cmd/lym/filelength_test.go:31`). Covered.
   - `doc.go` sits at exactly 1000 lines, which is at the cap. Covered.
7. **Commit messages.** The Root-Cause trailer is present and names the type-less error, which the diff fixes. There is no Pattern-Departure or Loosened-Check, and none is needed. The directive declares no PATTERN changes. Covered.

**Findings**

- **LOW · consistency** · `internal/battencli/catchup.go:31-32`
  - Summary: the `catchUpRefusal` doc still names two exit codes, "one code … for an unreachable origin and another for any other cause" and "Dobby reads neither". The diff adds a third, board-push-deferred, so the doc is stale.
  - Evidence: `catchup.go:31` and `drive.go:144-150`.
  - Fix: reword it to cover the board-push-deferred code, for example "one code for an unreachable origin, one for a board push a held lock deferred, and another for any other cause; Dobby reads none as a failing pass."

Outside my lens: the dobby's own catch-up classifies an `ErrPushDeferred` failure as a generic failure with a notice to the orch (`catchupwait.go`, `catchUpWaitReason`). The handler or the correctness lens should weigh this.

Tool calls:
1. Grepped the old message text, markdown docs of the exit codes, and production `dobbyengine.Deps{` builders. My context lacked a repo-wide search of these consumers.
2. Read the `dobbydeps.go` `Deps` builder head and its `boardDir` source, and grepped battencli for exit-code docs. My context lacked the binding behind the new `SyncBoard` wiring and the `catchUpRefusal` doc text.

No throwaway repositories were created.
