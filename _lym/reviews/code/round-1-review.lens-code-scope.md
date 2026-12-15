```yaml
lens: code-scope
outcome: reported
```

Task: trace every change in the diff to the board entry's goal points, and every goal point to the changes that build it.

**Decisions.** The answer key is the decision record alone. It has no `Added after Discussion` entries, so the goal points come from `## Idea`.
- G1: stop an outsider's issue at intake, before the board.
- G2: the agent leaves it open on GitHub and imports nothing.
- G3: the agent's report names it as waiting for the operator's vetting.
- G4: the `[dobby intake]` line names it the same way.
- G5: once vetted, it comes onto the board as an ordinary note that triage covers.
- G6: the board then holds no entry that triage silently skips for outsider text.

**Changes to decisions**

| # | Change | Traces to |
|---|---|---|
| 1 | `ImportIssue`/`importIssue` refuse an untrusted, unvetted issue through `WaitsForVetting` | G1, G2 |
| 2 | `vetted` payload key and `ImportRequest.Vetted`, for the operator's or an orch's session only | G5 |
| 3 | No import or strand write sets `outsider_text`; `anyUntrusted` and the `written` map are gone | G5, G6 |
| 4 | `checkIntakeStrand` and `judgeIntakeAdd` refuse a waiting issue, including a new note naming it | G1, G2 |
| 5 | The strand's `list` prints only the number, under `waiting` | G2, G3; also makes it safe to drop the mark in change 3 |
| 6 | The strand's `close` refuses a waiting issue (`issueToClose`, `checkListed`) | G2, "leaves such an issue open" |
| 7 | `intake start` prints `waiting` and starts no agent when every issue waits | G1, G4 |
| 8 | Intake stencil: leave the issue alone and write a `waiting` report line | G2, G3 |
| 9 | `Record.Waiting`, `waitingClause`, `intakeLine`, and the report parser's `waiting` case | G4 |
| 10 | The dobby hands untrusted issues to the agent, or posts the line itself when no agent starts (`reportWaiting`) | G4 |
| 11 | `State.Intake.Waiting`, so each issue is named once | Forced by 10, or the line repeats every interval |
| 12 | Generic `appendNew`, `issueRefs`, and "took in" reworded to "worked" in the line | Forced by 9 to 11 |
| 13 | Orch role, autonomy text, board skill, overview, `doc.go` files, `template.yaml`, help text, field comments | Forced by 1 to 11 |
| 14 | Dobby package doc condensed, and the `local_paths` sentence cut from the import help | Forced by the size caps that commits 97fbed50a and cb08c8799 name; the board skill still carries the cut sentence |
| 15 | Tests: rewritten rows, seeded marked notes, new operator-side test | Forced by 1 to 11 |

No change traces to nothing.

**Decisions to changes**
- G1: 1, 4, 7
- G2: 1, 4, 5, 6, 8
- G3: 5, 8
- G4: 7, 9, 10, 11
- G5: 2, 3
- G6: 3, for new imports only. Entries already marked are left as they are (see the finding).

**Findings**

1. **LOW, class `scope`**, `internal/boardengine/task.go` (`OutsiderText`), with `internal/dobbyengine/triage.go` (`covered`, `sweepCandidates`).
   - **Summary:** G6 is built only for new imports. A note an older build marked `outsider_text` is still skipped by triage and the sweep with no line saying so, and the operator has no way to vet it.
   - **Evidence for the skip:** `internal/dobbyengine/triage.go:109` and `:385` skip on `OutsiderText`.
   - **Evidence for no way out:** the new comment in `internal/boardengine/task.go` says "no write clears it". `importIssue` in `internal/boardengine/intake.go` returns the recorded no-op before it reads `Vetted`, so importing the issue again with `"vetted":true` changes nothing.
   - **Why LOW:** `_lym/landing/summary.md` discloses it under `## To check`. The two marked entries I found on this hub's live board are both tasks in a run (`board.json:388` and `:415`), so I found no note stranded there today. Another hub's board could still hold one.
   - **Fix direction:** let a vetted import of an already recorded issue clear the mark, or have the parent accept the gap for older entries.

**Tool calls**
- One search of the live `_bolt/board.json` for entries carrying `outsider_text` and for issues 462 to 464. My context held the code paths but not whether any marked note still stands.

No throwaway repository was created.
