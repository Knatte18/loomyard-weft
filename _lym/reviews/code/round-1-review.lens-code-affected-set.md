```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's changes force outside the lines it touches.

Per change, the set I found:
- **`checklistWaitLine` output, the new wait-line texts.** The set is `TestRenderChecklist` rows, `TestChecklistPoll_WaitLineKeepsTheNoteText` (`checklist_test.go:1336` reads the frame's last line), the `checklist` verb's help text, the summary, and `docs/overview.md:2070` ("Then come the state and wait lines"). All are covered: the tests are updated and the overview's wording stays generic and true. No other production reader of the checklist frame's last line exists. The only other hit, `battencli/overview.go`, does not read the checklist frame's wait line. No PATTERN entry, `pattern/` file or spec describes the wait line.
- **`checklistWaitLine` signature, new `waitErr` parameter.** Its one caller is `renderChecklist` (`checklist.go:231`), and it is covered.
- **`checklistInput.waitErr` field.** It is written by `checklistPoll` (`checklist.go:190`) and by the test harness (`checklist_test.go`, the `renderChecklist` call in the table loop). Both are covered.
- **`checklistPoll` hook-error handling.** The hook is wired through `reviewWaitingFor(location)` (`checklist.go:136`). The status verb has its own error path (`shedverbs/status.go:263`, reported as an error, and `:176`, the watch tail drops it), which the diff leaves alone. Covered; nothing outside is forced.
- **Doc comments on `checklistInput`, `checklistPoll`, `checklistWaitLine` and the in-body comment.** Each matches its branch, except the claim noted in the second finding below.
- **Commit messages.** The `Root-Cause:` trailer is present on `b8725e171`. The range has no `Pattern-Departure:` or `Loosened-Check:` trailers and needs none: old `"waiting on nothing"` exact-equality expectations were swapped for new exact strings, not loosened.
- **Declared PATTERN changes.** The directive declares none, so there is nothing to land.
- **Repository rules.** `PATTERN-code-conventions` holds: the new fixed phrases are named constants (`checklistNoWaitSource`, `checklistWaitResume`). The inline fragments are formatting glue, as at the existing awaiting branch, not a name or path that can go stale.

Findings:

1. **NIT, consistency, `internal/loomcli/checklist.go:110-111` (help text).** The `checklist` help text describes only two wait-line forms: the full reason, or the running row with no wait source. It leaves out the forms the diff adds: `running <row>, wait unreadable: <error>`, `paused, waiting on a resume[: reason]`, and `<state> at <row>, waiting on a resume`. Evidence: help text at `checklist.go:106-113` against the branches at `checklist.go:822-845`.

2. **LOW, consistency, `internal/loomcli/checklist.go:111` and `_lym/landing/summary.md`.** The help text and the summary carry the same text as `checklistNoWaitSource`: "waits on no gate, lock, verify or agent". So does the summary's claim that "the hook already covers every wait `lym loom status` knows of". If the handler's or the correctness lens's finding on the "agent" claim stands, both carry the same defect and must change with it. Evidence: the shuttle marker kinds are only `gate`, `background shells` and `held` (`internal/shuttleengine/waitmark.go:37`), so an agent mid-turn writes no marker; `reviewWaitingFor` (`reviewstatus.go:197-213`) reads only gate, parent-lock, verify and shuttle markers.

Tool calls:
1. Grepped the repository and the shared specs for `waiting on nothing`, `checklistWaitNothing` and "wait line". The manifest had no search for docs, specs or fixtures that quote the line.
2. Grepped for files naming `lym loom checklist` or reading a frame's last line, to find consumers of the frame's last line beyond the manifest.
3. Grepped `loomcli/doc.go`, `battencli/overview.go`, the `bootstrap_test.go`/`pane_test.go` hits, and `PATTERN.md`/`pattern/` for mentions of the wait line, to confirm the candidates from call 2 and check the rule documents.
