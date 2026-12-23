```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, I looked for what it forces outside the lines it touches.

**List: per change, the set found and whether it is covered**

1. **New required field `shedarbiter.Deps.Closed`**
   - Production constructors: loom's `arbiterDepsFor` and batten's `loadedArbiterDeps` both set it. Covered.
   - Tests that reach `Settle`: `arbiter_test.go` and `call_test.go` set it. Covered.
   - Bare `Deps{}` values in `drivewiring_test.go`, `battencli/drive.go:429` and `pairflow_integration_test.go:123` never call `Settle` with that value. Batten replaces `Judge`. No change needed.
2. **Behaviour: a handed-back attempt no longer settles a later stop at its key**
   - Driver: `resumeOpenAttempt` and `attemptClosed` already use the same rule. The spawn record compares `outcome.AttemptDir != before`, which holds for a fresh attempt. Covered.
   - Batten's hold: `arbiterstop.HoldReading` feeds `battenshed.StopHold`.
     - A stale hand-on is guarded by `since`, and a spent budget ends at the park marker. Covered.
     - A stale applied mark is not guarded. **Not covered, A1.**
   - Settling verbs: `circling.go` works from the in-flight marker, not the stop key. Unaffected.
   - Dobby's `ArbiterAttempts` lists every attempt. Unaffected.
   - Docs: the verb's help, `loomcli/doc.go` and `shedarbiter/doc.go` are updated. The `sheddriver` docs are only partly updated. **Not covered, A2.**
   - `TestCall_Rerun`'s doc comment is not updated. **Not covered, A3.**
   - `shed-template-driver.md:139` speaks of a re-run before the hand-back, on the LLM driver, which writes no settle records. It is still true.
   - `docs/overview.md:2102-2103`, the `shed.yaml` template comments and PATTERN-shed-driver's stop chain say nothing about reuse. Still true.
3. **Notice text gains `Reason: …`**
   - `readHaltStamp` and `stripStamp` cut at the last stamp opening, and the reason stands before the stamps. Unaffected by a `; ` in the reason.
   - `drive_test.go:477` matches only the opening of the line. Still valid.
   - The orch-role and spec texts quote no notice format.
   - The creel body limit I found is 64 KiB (`creelengine/pool.go:18`).
   - Batten's Land and Worktree-Teardown rows send their own `RowStopNotice` with `stop.Reason`. Unaffected.
4. **`driveNotices` signature**: its one caller is updated. Covered.
5. **`HandedBackSince` / `handedBackAfter`**: the three former copies of the loop now use them. Covered.
6. **`drive.go` shrank to 1030 lines**: the ratchet entry is lowered to 1030, as PATTERN-file-length asks. Covered.
7. **PATTERN entries**: none declared, and I found none made stale.
8. **Commit message**: carries a `Root-Cause:` trailer that names the defect the diff removes. No departure trailer, and I found none needed.

**Findings**

**A1: LOW, scope, `internal/arbiterstop/holdreading.go:83` (`HoldReading`)**
- Summary: batten's notice hold still selects the newest arbiter attempt by stop key alone, so an applied attempt already handed back switches the hold off for a later stop that now gets a fresh arbiter.
- Evidence:
  - `holdreading.go:83-91` copies the applied mark's time of the newest attempt at the key, with no hand-back check.
  - `battenshed/stophold.go:61-62` ends the hold at once on any applied mark, without comparing it to `since`. The hand-on test at line 76 does compare.
  - Before the diff, a repeated stop at such a key was always refused ("an applied resume left the stop key unchanged"), so no hold was right. After `call.go:157-168` it can spawn a fresh arbiter.
- Effect: until the new attempt's record is written, a batten poll can send the state-changed notice before the arbiter has judged the stop. The window is short, and I traced it by reading only; I did not reproduce it.
- Fix: in `HoldReading`, read the settle records before the attempt block. Skip the newest attempt when they hold a hand-back for the key later than its `SpawnedAt`; `sheddriver.HandedBackSince` is exported and the package already imports `sheddriver`. The awaiting branch at lines 54-61 has the same key-only lookup and needs the same check. Unverified: whether existing `holdreading_test.go` rows (lines 231 and 241 seed hand-backs) expect the old reading.

**A2: NIT, consistency, `internal/sheddriver/doc.go` ("The settle records at `shedrun.SettleRecords`…") and `internal/sheddriver/settle.go:3`**
- Summary: the package doc says "The repair cap, the one hand-over per build and the open tackler attempt are counted from them", but the open arbiter attempt is now decided from the settle records too.
- Evidence: that sentence in `doc.go`, against `shedarbiter/call.go` `Settle` and both `Closed` wirings. The `settle.go` header lists the uses and names neither attempt kind.
- Fix: write "the open tackler and arbiter attempts" in `doc.go`, and add the open attempts to the `settle.go` header's list.

**A3: NIT, consistency, `internal/shedarbiter/call_test.go:731`**
- Summary: `TestCall_Rerun`'s comment says the call "spawns nothing and returns or awaits that attempt's verdict", which the new row contradicts with `wantStarts: 1`.
- Evidence: `call_test.go:731-732` against the added row. The tackler's twin comment at `tackler_test.go:541` does name the skipped, handed-back attempt.
- Fix: delete the comment, since the docstring rules give a test function none.

**Tool calls (6)**
1. Grep for readers of attempt records and hold facts: the context showed `HoldReading` but not its consumer.
2. Grep of docs, specs, stencils and patterns for arbiter reuse and stop reports: the earlier search was narrower.
3. `NotifyParentHalt`, `HandBackNotice` and body limits: the notice's delivery path was not in context.
4. `stophold.go`, `dobbynotice.go`, `circling.go` and `driverprompt.go`: consumers one hop beyond the readers from call 1.
5. Grep for stamp parsers: needed to see whether the longer notice breaks a reader.
6. `TestCall_Rerun`'s doc, `readHaltStamp`, the `shed.yaml` template and the overview's arbiter lines: named by earlier results but not shown.

I created no throwaway repository.
