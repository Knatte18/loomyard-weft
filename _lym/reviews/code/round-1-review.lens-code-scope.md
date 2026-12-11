```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal point that asks for it, and checked each goal point for a change that builds it.

**Decisions.** The answer key is the decision record alone. There are six goal points under `## Goal`, no `Added after Discussion` entries and no `## Rulings` section.
- G1: a torn circling decision file wedges the review round.
- G2: a torn tackler attempt record fails the driver at every tackler stop.
- G3: a merge record read error replaces the record and drops its task base.
- G4: a torn step envelope record reads as a finished step.
- G5: the arbiter applied mark outlives a failed relaunch status write.
- G6: the shed docs omit the cancelled state and misstate a yield.

**Per change:**
- C1, `internal/shedadapters/circling.go` `createCirclingDecision`: temp file published with `os.Link`, `ErrExist` mapped to `ErrCirclingDecided`. Traces to G1, which names "a temp file and a no-replace rename (`os.Link` …)".
- C2, `circling.go` `settleCirclingAccept`: writes through `fsx.AtomicWriteBytes`. Traces to G1 ("the settle through an atomic replace").
- C3, `internal/fslink/linkcalls_enforcement_test.go`: allow-list entry for `circling.go:os.Link`. Forced by C1, because the link-call scan refuses `os.Link` outside fslink (`pattern/PATTERN-lym-files.md:145-157`).
- C4, `internal/sheddriver/recordjson.go` `writeRecordJSON`: writes through `fsx.AtomicWriteBytes`. Traces to G2.
- C5, `internal/sheddriver/seam_enforcement_test.go`: `fsx` added to the allowed imports. Forced by C4.
- C6, `internal/sheddriver/tacklerrecords.go` `ListTacklerAttempts`: skips a subdirectory that holds no `attempt.json`. Forced by G2's stated outcome. The goal's fix line names only the atomic write. But `fsx.AtomicWriteBytes` creates the attempt directory before its write (`internal/fsx/fsx.go:53`). After a failed write, the pre-change `ReadTacklerAttempt` returns an error for a directory with no `attempt.json` (`tacklerrecords.go:84-86`). So the atomic write alone keeps the goal's wedge: the driver fails at every tackler stop until someone deletes the directory by hand. The commit body of `0a5027e` records the skip, and so does the summary's Design decisions.
  - It needs no `Pattern-Departure:` trailer, since no PATTERN entry forbids it.
  - It does not change the spawn-budget count. The driver writes `attempt.json` before it spawns (`tacklerrecords.go:55-56`), so a directory without one held no spawn.
- C7, `internal/sheddriver/tacklerrecords_test.go`: the round-trip row's error assertion moves to an undecodable `attempt.json`. Forced by C6, and the `Loosened-Check:` trailer on `1bc0e01` names it.
- C8, `internal/landingshed/mergerecord.go`: new `ErrMergeRecordUndecodable` sentinel, and the doc comment updated. Traces to G3; the seam needs the sentinel to tell a decode failure from other read errors.
- C9, `internal/shedrecipe/entries_dependencyawait.go`: the `AlignTip` seam returns a non-decode read error; the comment and the function doc are updated. Traces to G3, including the goal's point about the comment above the seam.
- C10, `internal/shedverbs/steprecord.go`: `begin` and `write` go through `writeFileAtomically`. Traces to G4, which names both records.
- C11, `internal/shedarbiter/consume.go`: the mark is removed when the status write fails, and the doc is rewritten. Traces to G5, both the fix and the doc wording it asks for.
- C12, `internal/shedengine/doc.go` and `run.go`: name cancelled and say a yield after the resume write leaves the status running. Traces to G6, taking the doc-only option.
- C13, `internal/testkit/fsizekit`: new test kit. Forced, as test support for the new tests of C1, C4, C10 and C11.
- C14, the new `*_linux_test.go` files and `entries_dependencyawait_unix_test.go`: each tests a traced change (C1/C2, C4/C6, C10, C11, C9).

**Per decision:**
- G1: C1, C2 (C3 forced)
- G2: C4, C6 (C5, C7 forced)
- G3: C8, C9
- G4: C10
- G5: C11
- G6: C12

**Findings:** none. Every change traces to a goal point or is forced by a traced change, and every goal point has a change that builds it. C6 is the one change beyond the goal's literal fix line. I judge it forced by G2's stated outcome, not unrequested scope.

No throwaway repositories created.

Tool calls:
- `git diff --stat` over the review range: my context held the per-package pieces, but not a check that no file outside those packages changes.
