```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I mapped each change in the diff to the goal point of the board entry it builds, and checked the reverse.

**Decisions.** The record has no `Added after Discussion` entries, so the two "What to do" points of the board entry under `## Goal` are the decisions:
- **G1:** keep lym's own `_lym/kept/asks` records out of the guard's "records" check, or blame the judge for a write only when it can be tied to the judge's own process.
- **G2:** close the judge window when the judge session ends, so a resume does not reopen it.

**Changes, each traced:**
- **C1 — the window starts at the clean re-check.** `SessionMark.CheckedAt` (`internal/driftengine/records.go:91-93`). `recordGuardHalt` stores it for a check of a session that has not returned and that names no change (`verify.go:776-779`, `:803`). `changeTime` then starts the window there and adds the "before the guard check" wording (`verify.go:757-764`). Traces to G2.
- **C2 — docs follow C1.** The `doc.go:273-274` sentences and the comments on `changeTime` and `recordGuardHalt` (`verify.go:733-734`, `:772`). Forced by C1.
- **C3 — test.** The `AResumedRunsWindowStartsAtTheCheckThatFoundNothing` row (`verify_test.go:1897-1934`). Forced by C1.

**Decisions, each traced:**
- **G1 — no change in the diff.** The change description says `bad309726` (#373) already exempts the asks; that commit is an ancestor of the merge base `62b8de13f`. At HEAD, `judgeAskCopies` (`judgesnapshot.go:448-504`) exempts the kept `asks.json` and the report copies of the spawn's own asks, and `Changes` uses that list on the records side (`judgesnapshot.go:315`, `:337`).
  - The exempt paths are built with `worktreeRel(d, files.KeptRecordPath())`, and `Kept` comes from `ParentReviewFilesOf(location.AnchorPath())` (`driftwiring.go:177`). So a checkout whose `_lym` sits under a subdirectory yields `src/.../_lym/kept/asks/...`, the form in the incident note.
  - When the snapshot has no copy, the fallback reads `_lym/kept/asks/asks.json` through `FileAt`, which is anchor-relative (`fabricengine.AnchoredFileAt`, `driftwiring.go:200-202`). That is also right.
  - The exemption ties a write to the judge's own spawn by its seed, which is the entry's second option. G1 is built, by code that predates the range; it is no scope gap.
- **G2 — built by C1, but only in part** (finding 1).

**Unrequested scope:** none. Every hunk is C1 or forced by it, and the range carries no `Pattern-Departure:` trailer.

**Findings**

1. **MEDIUM, scope** — `internal/driftengine/verify.go:774-793` (`recordGuardHalt`) and `:737-764` (`changeTime`).
   - **Summary:** G2 asks for the window to close when the judge session ends. The diff instead restarts it at a clean re-check, so a judge that ended without returning Done still leaves the window open across the halt.
   - **Path:**
     1. `runAgent` returns a non-Done outcome without reaching `judgeSessionChanged` (`verify.go:1118-1120`). So no `GuardHalt.At` is recorded and the mark stays open.
     2. On resume, `settleOpenSession` calls `changedSince(..., false)` (`verify.go:638`).
     3. If that check finds a change, `recordGuardHalt` takes the `default` or `mark.GuardHalt != nil` branch with `returned` false (`verify.go:783-792`). `At` stays empty and `CheckedAt` stays unchanged.
     4. `changeTime` then sets `windowEnd = stamp(now)` (`verify.go:746`) and starts the window at `OpenedAt`, or at an older `CheckedAt`.
   - **Effect:** a file written while the run sat halted after that judge ended reads as "inside the judge session's window from &lt;opened&gt; to &lt;now&gt;, so by the judge session or a process working beside it". That is the misattribution the entry describes.
   - **Evidence:** `verify.go:746-764`, `:777-793`, `:1118-1120`.
   - **Caveat:** when such a chair is still live, the session has not ended in the entry's sense. Recording an end time is therefore only sound for a chair the probe finds gone. Neither the commit message nor the change description says this path is left out.

Tool calls:
- `sed -n 200,215p internal/loomcli/driftwiring.go` plus `grep durableRel`: to learn whether `FileAt` paths are anchor-relative, which settles G1 for a `_lym` under a subdirectory. My context held only the `Deps` literal up to line 200.

Throwaway repositories created: none.
