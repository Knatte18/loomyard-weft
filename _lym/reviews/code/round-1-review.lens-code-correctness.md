```yaml
lens: code-correctness
outcome: reported
```

Task: review the code-correctness lens, running each added or changed function and branch with concrete inputs.

**Each function or branch, the case I ran, and whether it is correct**
- `KeptRecordPath` / `KeptReportPath` (exported renames): with Kept=`<anchor>/_lym/kept/asks`, number 3, they return `.../asks.json` and `.../ask-3.report.yaml`. Correct.
- `ReadParentAskCopy`: with a missing path it returns (zero, false, nil). `state.ReadJSON` tolerates a missing lock (state.go:112-118), so a read creates nothing. A file that does not decode returns an error. Correct.
- `readKeptParentAsks`: it is the old body through the new reader, and its error still names the way forward. Correct.
- `TakeJudgeSnapshot`, ask-copy clear: with no earlier `asks.json` in the snapshot dir, the ErrNotExist is ignored. Any other remove failure returns an error. Correct.
- `TakeJudgeSnapshot`, ask-copy take: with JudgeParent nil or Kept empty it skips. With the records checkout holding the record it copies the file. With the record absent it writes no copy. A Stat error other than not-exist, such as EACCES, writes no copy without an error. That mirrors the existing decision-record branch, so I raise no finding.
- `keptAskFiles`: nil JudgeParent gives false, empty Kept gives false, set gives true. Correct.
- `judgeAskCopies`, no JudgeParent: returns nil, nil. Correct.
- `judgeAskCopies`, records checkout has no kept record: returns nil. Correct. A deleted record that the snapshot held is then not exempt, so `checkoutChanges` names it as deleted.
- `judgeAskCopies`, kept record undecodable: returns a bare error with no way forward. The error aborts `Changes` and every resume. **Finding 1.**
- `judgeAskCopies`, snapshot copy missing while the record already held review asks (a snapshot taken before this change, or a copy that was never taken): before is empty. Index 0 is a non-judge ask, so the function returns nil, the record is named, and the resume halts again. **Finding 3.**
- `judgeAskCopies`, snapshot copy undecodable: returns a bare error. Same shape as Finding 1, folded into it.
- `judgeAskCopies`, ask removed (len(now) < len(before)): returns nil, so the record is named. Correct.
- `judgeAskCopies`, earlier non-judge ask changed in place: rejected. Correct.
- `judgeAskCopies`, earlier judge ask turned into a non-judge seed: rejected. Correct.
- `judgeAskCopies`, earlier non-judge ask given a judge seed: the seed differs, so it is rejected. Correct.
- `judgeAskCopies`, new non-judge ask: rejected. Correct.
- `judgeAskCopies`, new judge ask that is then answered: the record and `ask-N.report.yaml` are exempt. Correct.
- `judgeAskCopies`, judge ask whose Number collides with a non-judge ask's Number, either newly added or an earlier judge ask renumbered (only Seed is pinned): the non-judge ask's report copy is exempted. **Finding 2.**
- `judgeAskCopies`, check run between `keepParentAsks`' report-copy write and its record-copy write: the ask is already in the record from `RecordParentAsk`, so its report path is exempt. Correct.
- `judgeAskCopies`, seeding from the kept copy on a fresh live record: `restoreParentReports` rewrites `Report` on every done ask, non-judge asks included (parentreview.go:284-302), and `keepParentAsks` writes them back. When the live path differs from the kept one, a non-judge ask changes and the record is named. **Finding 4.**
- `Changes` exempt closure: `slices.Contains(askCopies, rel)`, with nil askCopies matching nothing. Correct.

**Findings**

1. MEDIUM, design, `internal/driftengine/judgesnapshot.go:448-451` and `455-458`.
   - Summary: a kept ask record, or a snapshot copy of it, that does not decode makes `JudgeSnapshot.Changes` return a bare error ("drift: read the kept ask record: …") with no way forward. It is not named as a change.
   - Why it matters: the judge session can reach and corrupt the kept record. Its edit then turns a guard halt into an error, and every resume repeats it through `changedSince` (verify.go:693). Before this diff, such an edit was named as `records: … was changed` with the restore way forward (verify.go:729).
   - Fix: treat an undecodable copy as "no exemption" so the path is named, or add a way forward to the error.
   - Evidence: judgesnapshot.go:448-458, verify.go:691-695, burlerengine/parentreview.go:277-279.

2. MEDIUM, design, `internal/driftengine/judgesnapshot.go:464-477`.
   - Summary: report-copy exemptions come from each judge ask's `Number`, which is never checked to be unique or unchanged. A judge-seeded ask added with, or renumbered to, the Number of a non-judge ask exempts that ask's `ask-<n>.report.yaml` copy.
   - Effect: an edit of a Code-Review ask's kept report passes the guard. That is outside the bound doc.go:115 states ("an edit of the kept ask copies that changes only drift judge asks").
   - Evidence: line 466 lets a judge ask differ in any field but Seed. Line 469 admits any new judge-seeded ask. Line 473 maps `ask.Number` to the report path.

3. LOW, design, `internal/driftengine/judgesnapshot.go:455`.
   - Summary: a missing snapshot copy is read as "held no ask" (`before, _, err`). A session whose snapshot predates this change, or whose copy was not taken, meets a record that already holds earlier review asks. The exemption fails, and the resume halts again on `asks.json`, which is the reported bug.
   - Why it persists: the resume compares against the stored snapshot and retakes it only when the snapshot is lost (verify.go:598-615, 631-638).
   - Evidence: judgesnapshot.go:455-470, verify.go:603.

4. LOW, design, `internal/burlerengine/parentreview.go:284-302` with `internal/driftengine/judgesnapshot.go:466`.
   - Summary: a seed from the kept copy during the judge window rewrites `Report` on every done ask, non-judge asks included. The judge gate's `ReadParentAsks` triggers that seed when the live record is missing, and `keepParentAsks` writes the result back.
   - Effect: whenever that live path differs from the recorded one, lym's own write changes a non-judge ask, and the guard names `asks.json`. Lym's own write halts the run.
   - Evidence: parentreview.go:219-224, 235-261, 284-302; judgeparent.go:131.

Throwaway repositories created: none.

Tool calls:
- `grep` of `state.ReadJSON` in `internal/state/state.go`: to learn whether a read creates the lock file and how a decode failure surfaces. The manifest held only its callers.
