```yaml
lens: code-affected-set
outcome: reported
```

The diff leaves no member of its affected set wrong, so I have no findings.

**Change 1: the new `SessionMark.CheckedAt` field (`checked_at`) in `internal/driftengine/records.go:91-93`**
- **Writer.** `recordGuardHalt` (`verify.go:776-803`) is the only one, and it is covered. Three other places rewrite or replace the mark:
  - `openJudgeSession` (`verify.go:590`) builds a fresh mark, so it starts with no `CheckedAt`. That is correct.
  - `closeJudgeSession` (`verify.go:438`) zeroes the whole mark, which clears it. That is correct, and the change description says so.
  - `resumeJudgeSession` (`verify.go:598-615`) does not touch the mark, so `CheckedAt` carries over.
- **Readers.**
  - `changeTime` (`verify.go:757-763`) is covered.
  - `driftJudgeSessionOpen` (`internal/loomcli/driftwiring.go:85-95`) reads only `.Open`, so it is unaffected.
  - `judgeAskCopies` (`judgesnapshot.go:457`) reads only `SpawnID`, so it is unaffected.
  - `ExpectSession` shares the `SessionMark` type, but `expect.go:211-251` never sets or reads guard fields. This is the same as the existing `GuardHalt`, so it is unaffected.
- **Decoding.**
  - `ReadRecords`/`decodeRecord` (`recordsguard.go:71-80`) use plain `json.Unmarshal`, and `ReadScope` uses `state.ReadJSON`. Both accept unknown keys, so an older binary reads the new key without error.
  - On a rewrite, `internal/state` merges structs key by key (`internal/state/doc.go:20-25`), so an older binary keeps `checked_at` inside `judge_session`.
  - An older binary's close writes a zero mark, which omits `judge_session`. That key is declared, so the merge does not bring the old one back.
  - This complies with PATTERN-tolerant-records.
- **Fixtures and tests.** `judgesnapshot_test.go:76` writes a raw `judge_session` with no `checked_at`, which is still valid. `expect_test.go:389-439` builds `SessionMark` values without the field, which is unaffected.

**Change 2: the new `changeTime` wording, "before the guard check at … found the judge session unchanged", and the window now starting at `CheckedAt`**
- A search of Go code, markdown, YAML and templates finds the strings "judge session's window" and "found the judge session unchanged" only in `verify.go` and `verify_test.go`.
- No stencil, spec or doc quotes the halt wording. The `_bolt/_lym/specs` tree has no judge-guard window text; the only hit, `docs/research/.../report.md`, is a measurement report and is exempt.
- The `changeTime` doc comment (`verify.go:732-736`) is updated. The `changedSince` doc comment (`verify.go:685-690`) and the `GuardHalt.At` comment (`records.go:98-99`) stay accurate.
- The existing assertions at `verify_test.go:1841`, `1853` and `1894` still hold, since `CheckedAt` is empty on those paths or the earlier branches return first.

**Change 3: `recordGuardHalt` now writes the records on a clean check of a session that has not returned, adding one records commit**
- The only caller of that path is `settleOpenSession` (`verify.go:638`), and the pass re-reads the records after it (`verify.go:181`). Covered.
- The one test that counts commits (`verify_test.go:566-575`) runs a pass with no open mark, so it is unaffected.
- The extra commit moves the records HEAD. A later return's `Changes` then lists `scope.json` and `judged.json` through `RecordsChangedSince`, and `lymWrittenRecords` exempts them while they match their commit (`judgesnapshot.go:545-566`). Covered.
- The existing assertions at `verify_test.go:1869` (mark open, halt cleared) still hold.

**Change 4: the two new sentences in `doc.go` at lines 273-274**
- They agree with the code, and no other package doc or rule document describes the window.

**Rules and commits**
- No PATTERN changes are declared, and none are needed.
- The range carries no `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed.
- Commit `3752b3a3d` carries a `Root-Cause:` trailer, and commit `4a6db871a` changes only comment wrapping.

Outside my lens, for the correctness lens: when a snapshot is lost and retaken, `resumeJudgeSession` (`verify.go:603-614`) takes a new snapshot but leaves a stale `CheckedAt`, or none. The window then starts at the older time.

I created no throwaway repositories.

Tool calls:
1. A grep for readers of `JudgeSession`/`SessionMark`/`recordGuardHalt` and the new halt wording outside `verify.go`; my context had only the `driftengine` hits.
2. A grep of the specs, docs and stencils for the judge-guard window; my context had not searched them.
3. A grep of the `internal/state` doc and `keep.go` headers for the nested unknown-key merge rules; my context had only the PATTERN-tolerant-records summary.
4. A grep of `verify_test.go`/`commitstore_test.go` for tests that count commits, to see whether the extra records commit breaks one; my context lacked this.
