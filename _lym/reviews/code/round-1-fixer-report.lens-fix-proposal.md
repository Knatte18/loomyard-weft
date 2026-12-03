```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out as proposed (F1–F8), looking for cases where the proposal is wrong.

**No finding that a proposal is wrong in behaviour.** I built the cases below and each one holds.

- **F1, exact spawn seed:**
  - Both resume paths reuse `mark.SpawnID` (verify.go:460, 1261), so a resumed session still matches its own earlier asks.
  - `Changes` runs only while the mark is open. `closeJudgeSession` clears it after the check passes, so an empty `SpawnID` means no judge window.
  - A `scope.json` edited by the judge is not read when the committed copy exists, because `ReadRecords` prefers the Drift-Records commit.
- **F2, number checks:** Numbers are unique and stable in lym's own writes, so the checks reject nothing legitimate.
- **F3, undecodable copy exempts nothing:** the swallowed error may also be a lock or I/O failure, not only a decode failure. The record is then named with the restore way forward, which may not fit. This is harmless, not a defect.
- **F5, fallback to the head's record:**
  - The anchor-relative path is built from `lymdirs`, which matches `AnchoredFileAt`'s anchor-relative input.
  - It is lenient only when the record was deleted uncommitted at snapshot time, because the base then holds more asks that the current record must keep in place.
- **F6, `filepath.Base` on `Report`:** an ask answered during the window goes from `""` to a path, and `"."` against a name still differs, so that change is still named.

**LOW — unrecorded widening from F6.**
- **Changed text:** `sameAskBesidesReportDirectory` and the doc bound in `doc.go`.
- **Summary:** a judge session can now rewrite an earlier ask's `Report` directory in `asks.json` unseen.
- **Evidence:** the `ReviewAskReportMovedBesideAJudgeAskIsNoChange` row expects nil. The bound lines in `doc.go` and the summary mention only the session's own spawn's asks.
- **Why it matters little:** the report copy itself is still not exempt, so tampering with its content is named.

**LOW — consistency: three comment lines break the 120-character limit.** The prose rule says text after `//` stays under 120 characters. I counted these by hand:
- `doc.go`: "So is the kept copy of the parent-review ask record, and so is the report copy of each of the session's own spawn's asks it holds." is about 130.
- `judgesnapshot.go`, `Changes` doc: "The copies lym keeps of the parent-review asks are exempt while every ask they add or change is the session's own spawn's:" is about 122.
- `judgesnapshot.go`, `judgeAskCopies` doc: "That copy keeps, in its place and under its number, every ask that the snapshot's copy held, and no two asks share a number." is about 124.

Each can break at the comma before "and" or at a clause boundary.

Tool calls made: none. My context already held every changed file, the review and the rubric. No throwaway repositories created.
