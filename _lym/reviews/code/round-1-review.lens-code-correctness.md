```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each function and branch the diff adds or changes on a concrete input and checked the result.

**Functions and branches checked**

- `dependencyAwait.Call` step 1:
  - settled record with an amendment record present → reroute. Correct.
  - settled record with no amendment record → clears the plan-ahead mark and is Done. Correct.
  - no record at all, after-plan → clears the mark. Correct.
  - before-plan phase → Done. Correct.
  - An unreadable amendment record → the error propagates. Correct.
- `realign`:
  - Merged=false, then a capture Stuck → Stuck, nothing marked. Correct.
  - Merged=true → gate and route only. Correct.
  - Realigned=true and Merged=false → no fixer, then the aligned tip, the merged mark and the route. Correct when the mark was committed. Wrong when the mark was only written; see F1.
- `reAlignPlan`:
  - fixer failure → Stuck. Correct, but a readRowAttempts halt reason gets a second, misleading way forward (F4).
  - error from the cap read → the error propagates. Correct.
  - over the cap → Realigned committed, then the aligned tip, the merged mark and the Stuck. Correct on the straight path. Wrong on the error, cancel and crash paths after the mark (F2).
  - no entries → Realigned committed. Correct.
- `recordEntries`:
  - recording refused → mark put back, Stuck. Correct.
  - recording fails with an error → mark put back, error. Correct.
  - crash after setMark(true) and before the verb's commit → wrong (F1).
  - verb commits, then refuses through `committedLacksEntry` → the mark is put back only in the working copy while HEAD holds Realigned=true. HEAD and the working copy disagree until the next mark commit, which commits false; minor, folded into F1.
- `route`:
  - amended with findings → settle and reroute. Correct.
  - not amended, no findings → settle, clear and Done; a failed clear followed by re-entry still reaches Done. Correct.
  - not amended with findings → Stuck naming decision add plus resume, or a goto to Plan-Write, and no goto to Plan-Burler-Review. Correct.
- `reroute`, `clearAheadOf`, `amended`, `stuck`: correct. `stuck` returns the context's error once the context has ended, which feeds F2.
- `realignCardCount`: input {a,b},{b},{},{} gives 4. Correct. The count trims card names, but `cardsSentence` records them untrimmed, so the recorded text and the count can disagree on padded slugs (NIT, not filed).
- `cardsSentence`: empty and non-empty cards. Correct.
- `PlanGateFindings`:
  - plan that does not parse → one finding F1 naming no card. Correct.
  - missing plan directory → a `PathError`, returned as the row's error rather than a Stuck. Acceptable.
  - informational findings are dropped. Correct.
- `driftengine.Recapture`:
  - drift off, no scope, scope off, or a deferred scope → none taken, no commit. Correct.
  - config fails to load → a reason naming resume. Correct.
  - a held lock is waited on, then the passed capture on the tip is skipped. Correct.
  - detached start → waits, then reads the record: none found gives a halt; passed on the tip gives none; failed gives a halt. Correct.
  - breakaway refused → runs in process. Correct.
  - in-process `RunCapture` error → returned, after the commit of the drift directory. Correct.
  - precondition refused → halt carrying the defer prefix. Correct.
- `startMainCapture` refactor: Drift-Baseline's outcomes are unchanged. Correct.
- `CheckMainCapture` and `deferAdmitted`: at Dependency-Await, running is admitted for capture; a blocked capture halt is admitted for capture and defer; any other halt is refused. Correct.
- `RunAheadAlign`:
  - Spent=1 on entry → charged to 2, two turns left, terminal at 3. Correct.
  - Spent=3 → reset to a fresh session. Correct.
  - start failure → charge taken back, marked transient. Correct.
  - session ends with no report → failure text. Correct.
  - record that does not decode → failure (F4).
- `aheadAlignSession.check`:
  - a pass after a re-prompt, and terminal once the turns are spent. Correct.
  - an error writing the charge → `s.err`. Correct.
- `ParseRealignReport`:
  - empty file → an empty report, valid. Correct.
  - YAML not a mapping → error. Correct.
  - blank or duplicate title, title with a line break, empty card → refused. Correct.
- `CheckRealignReport`: an uncovered finding and an unknown finding id → problems; no findings and no entries → nil. Correct.
- `AheadAlignTable`: required fields and the optional `plan_dir`. Correct.
- `archiveStaleRealignReport`: an absent report is ignored. Correct.
- `fillRealignSeams`, the `Realign` seam: when the merge record is absent, its `found` value is ignored, so `from` silently falls back to MergedTip and the range is empty (F3).
- `renderLandingCommits`: no slugs, and a slug with no commits. Correct.
- `realignCap`: int, int64, a whole float, 0, a string, no setting named. Correct.
- `fabricengine.LandingCommitsBetween`:
  - commits are keyed by the trailer value, which Finalize writes as the slug (finalize.go:177). Correct.
  - a ref that does not resolve → error naming it. Correct.
- `recordAheadAlignEntries`:
  - success → "". Correct.
  - refusal → the `error` field of the JSON envelope (output.go:34). Correct.
  - with an empty strand name, `decisionCallerRefusal` returns ""; notices are posted as the LOOM program. Correct.
- `decisionVerb`, the in-process label:
  - `by=ahead-align` with entries → admitted.
  - `--by ahead-align` from the flags (aheadAlign nil) → refused. Correct.
- `decisionEntries`: the in-process entries pass through untrimmed. The heading uses the raw title while the amendment record and the realigned mark use trimmed titles. Correct, given that the parser rejects blanks.

**Findings**

**F1**
- Severity: MEDIUM
- Class: design
- Location: `internal/loomshed/dependencyawait.go`, `recordEntries` (the diff's setMark before RecordRealign)
- Summary: the realigned mark is written to the working record before the recording commits it, so a crash between the two loses the entries on re-entry.
- Detail: `setMark(true, titles)` writes Realigned=true to the working plan-ahead record. Only the decision verb's commit inside `RecordRealign` commits it. Suppose the process dies after `setMark` and before the verb appends: before its lock wait, status read or append, all of which can take seconds. The re-entry then reads Realigned=true from the working file, and `realign` skips step 6. It sets the aligned tip, commits the merged mark, which now carries Realigned=true, and routes. With a clean gate and no amendment record, the row settles and is Done with the fixer's proposals never recorded. With findings, it is Stuck without the proposals. This breaks D5's "no lost entries" rule: a re-entry must skip step 6 only when its mark was committed with the entries. `RealignedTitles` is never compared with the decision record or the amendment record to detect this.
- Evidence:
  - diff 012, lines 278-289 (setMark, then RecordRealign)
  - diff 012, lines 204-214 (skip on `!record.Realigned`)
  - `aheadwiring.go` recordAheadAlignEntries: the commit happens inside `decisionVerb`, after lock, status, append (decision.go, decisionVerb body, `deps.commit()` after `deps.append`)

**F2**
- Severity: MEDIUM
- Class: design
- Location: `internal/loomshed/dependencyawait.go`, `realign` and `reAlignPlan`, over-cap branch
- Summary: the over-cap Stuck is not persisted, so an error, cancel or crash after its realigned mark loses it, and a re-entry can settle to Done without the parent seeing the report.
- Detail: over the cap, `reAlignPlan` commits Realigned=true with no titles, which is the same mark as "no entry proposed". It then returns the over-cap reason only in memory. `realign` next calls AlignTip and the merged mark, then `p.stuck(ctx, overCap)`. An AlignTip or merged-mark error, a context ended at `stuck` (which then returns `cancelErr`), or a crash before the status write all lose the reason. The re-entry sees Realigned and skips the fixer, or sees Merged and goes to the gate and route. With a clean gate and no amendment record it marks the record settled, clears ahead_of and is Done. The report's path and the "proposals dropped" warning are never shown, and the plan stays un-re-aligned against what landed. D7 has the over-cap path end Stuck for the parent, naming the report.
- Evidence:
  - diff 012, lines 215-223 (AlignTip and the merged mark before `stuck(overCap)`)
  - diff 012, lines 248-258 (the mark has no over-cap marker)
  - diff 012, lines 353-358 (`stuck` returns `cancelErr`)

**F3**
- Severity: LOW
- Class: design
- Location: `internal/shedrecipe/entries_dependencyawait.go`, the `Realign` seam in `fillRealignSeams`
- Summary: with no merge record, or one with no task base, the fixer is silently given an empty range, `from` = `to` = MergedTip.
- Detail: `merge, _, err := landingshed.ReadMergeRecord(...)` discards `found`. When the record is gone, for instance one the aligned-tip seam rewrites anew without TaskBase, `from` falls back to `request.MergedTip`. `LandingCommitsBetween(tip, tip)` then yields nothing, and the prompt says "none in the range" for every dependency. Nothing reports this, so the fixer reads a false account of what landed instead of D7's range from the parent tip last merged into the task. The fallback should be refused, or fall back to the record's plan-ahead base, with a way forward.
- Evidence:
  - diff 014, lines 119-126
  - parentalign.go:24 and parentalign.go:42 (taskBase is "empty when no merge-base read is wired")

**F4**
- Severity: LOW
- Class: design
- Location: `internal/loomshed/dependencyawait.go`, `reAlignPlan` fixer-failure branch, together with `landingshed.RunAheadAlign`
- Summary: an attempt record that does not decode gives a Stuck whose appended way forward ("resume, which runs the fixer again") fails until the file is removed.
- Detail: `readRowAttempts` returns a failure reason that already reads "…way forward: remove &lt;path&gt;…, then `lym loom resume`". `RunAheadAlign` passes it on as `Failure`, and `reAlignPlan` formats `"%s; way forward: %s, which runs the fixer again, or %s"`. The reason therefore carries two `way forward:` clauses, and the second one, resume, gives the same failure again.
- Evidence:
  - fixerattempts.go:833
  - diff 008, lines 269-271
  - diff 012, lines 241-243

**Tool calls**

1. `deferAdmitted`'s state check, `parentalign.go`'s `taskBase` source, the shape of `output.Err`, and `checkDarnRecord`. My context had the call sites of these but not their bodies, and I needed the bodies to run the defer, `from`-tip, refusal-decode and caller-check paths.
