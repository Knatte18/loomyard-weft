```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff to the board entry's goal points and the "Added after Discussion" entry (lens code-scope).

**Changes → decision**

| # | Change | Traces to |
|---|---|---|
| 1 | `stopclass`: a third halt goes to the orch; `RepeatingStop` | A |
| 2 | `sheddriver` landing re-run on `RepeatingStop`, its rule text and tests | forced by 1 (keeps the third halt from being re-run) |
| 3 | `kind-run-notice`, `orch-role` and `verdict-orch`: a repeating stop is the orch's, posted only when it cannot settle it | A, G |
| 4 | `orchsilence.go`, `chaserules`, `chaseline`, `knockoff.go`, `State.OrchSilence`: one post per silence; stall posts and their copies to the orch removed | B |
| 5 | creel `unread-since` (engine, protocol, server, client) and `dobbyOrchReading` | forced by 4 |
| 6 | `role-chases`, `kind-chase`, deleted `autonomy-chase-posted`, `chase-wait` help | B |
| 7 | `role-raddle-split`, `orch-role` pointers, `SplitReadyPhrase` removed from creel and slack, `digest` help | C |
| 8 | Operator-step halts not posted; `operatorStepWay` removed; relay note text | D |
| 9 | Action release as a user note (`actionreports`, `ActionDeps.FileNote`/`CloseNote`, `usernote.go`, `action-operator-release`, `kind-notice`) | D |
| 10 | `orch-role`: machine steps and open user notes in the overview; `reach-board-and-slack` | D, G |
| 11 | Reminder rows cut to PR-Review; Sampler-Session moved to `AwaitRows` | E; the move is forced, since it keeps the row a declared wait |
| 12 | Halt posts kept over a pause, stall posts dropped (`openPosts`, `holdKnockOffs`) | forced by 4 |
| 13 | `promptorigin.go`, `engine.go` seam, `hook.go`, `Away.Undecided`, contract test | Remote Control must not end away |
| 14 | `agentQuestions` moved; `filelength_test.go` ratchet lowered from 1045 to 1034 | forced by the file-length ratchet |
| 15 | `hubview` comments, glossaries, `overview.md`, two PATTERN files, package docs, Slack reach warning text | forced by 1, 4, 8, 9 |

No change traces to nothing.

**Decisions → changes**

- **A:** 1, 2, 3.
- **B:** 4, 5, 6.
- **C:** 7. `RaddleModeAt` (`internal/loomengine/raddletable.go:50-59`) gives new runs only auto or parent mode, so the orch is the approver whenever approval is asked for.
- **D:** 8, 9, 10. Partly built, see finding 1.
- **E:** 11, 12.
- **F:** no change needed. The merge-ready kind and the PR-Review reminder stand.
- **G:** 3, 10.
- **"Nothing is posted when work is done or has landed":** no change needed, as today.
- **Remote Control does not end away; a typed line does:** 13.
- **To settle, whether the transcript holds the message in time:** 13. It works either way, through `Undecided`.
- **To settle, whether anything else sets `queueSkipSlashCommands`:** 13. The summary says a prompt Claude Code submits itself can have it, so both fields are required.
- **Contract test, and an unreadable mark does as today:** 13. The summary says the contract test was not run.

**Findings**

1. **MEDIUM, scope, `internal/beamcli/dobbydeps.go:817`**
   - **Summary:** a run waiting at Sampler-Session loses its reminder and gets no user note, so decision D is half built for it.
   - **What the key asks:** the entry's table lists the Sampler-Session reminder among the nine posts, settled by "the operator, in the run's own pane". Row D asks for "A user note on the board, and part of the overview when the operator is back. No post and no reminder".
   - **What the diff does:** it takes `NameSamplerSession` out of `Rows` and adds it to `AwaitRows` (`dobbydeps.go:860`), whose own comment says the operator "works at the machine" there. As an await row it also raises no idle or overrun chase (`internal/dobbyengine/runstall.go`, `declaredWait`), so the orch is not prompted either.
   - **Why no note follows:** the user notes I saw filed are for operator-step halts (`internal/relayengine/held.go:111`), asked steps (`stepnote.go`) and action releases (`actionreports.go`). A running child at this row is none of them. `docs/overview.md` now states "No step the operator must take at the machine is posted or reminded of: it stands as a user note on the board", which is untrue for this row.
   - **Direction for a fix:** file one user note when a child's wait at Sampler-Session starts and close it when the child leaves the row, through the seams `ActionDeps.FileNote` and `CloseNote` already use. Otherwise a ruling that this row needs no note, with the overview sentence narrowed.

**Tool calls**

1. Decision record, diff stat and commit messages: the compacted context held only a summary of them.
2. Contracts, docs and wiring hunks: only summarized in context. Output was cut within `hubview/inbox.go`.
3. Engine hunks: only summarized in context. Output was cut within `capabilities.go`, so I trace the `hook.go` and `engine.go` hunks from the summary's account of them.
4. Hunks of `cmd`, `reportcli`, `hubview`, `sheddriver` and `slackengine`, plus greps for the origin mark and Sampler-Session: not in context.
5. Landing summary, `claudeengine/doc.go` passage and the start of the contract test: needed to see whether the two "to settle" points were answered.

I created no throwaway repository.
