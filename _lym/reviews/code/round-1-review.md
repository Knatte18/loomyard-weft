---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    location: internal/weaverengine/verify.go:254
    origin: lens:code-correctness
    summary: "With several failing identities and a long card hint, the clip on a stop's cause can still cut the log path out of the spent-fixers reason, because the hint is rendered after the path."
    fix: "In spentFixersCause, save report.LogPath in a local, set report.LogPath to the empty string before calling runplan.RenderVerifyGateFailure, and append \"Full log: <path>\" after the rendered failure when the saved path is not empty (a dirty tree has none). The path then closes the cause and sits in the tail that clipBytes keeps. Do not clear report.Hint instead: the renderer would then say that no recorded card touched a failing package, which can be false. Leave RenderVerifyGateFailure's order alone, since RenderVerifyGateFindings' text is meant to stay unchanged. Correct the doc comment's last sentence to say that the output tails are left out and the log path comes last so that the path outlasts the bound, without promising that every identity of a long list does. The assertion on \"Full log: \" in requireSpentFixersStop still applies, and no new test is needed."
  - id: F2
    severity: LOW
    class: design
    location: internal/weaverengine/run.go:837
    origin: lens:code-correctness
    summary: "len(st.Fixers) also counts a fixer whose spawn failed, so the reason can say more fixers ran than did."
    fix: "Pass the number of entries in st.Fixers whose Record is not nil instead of len(st.Fixers), since gatefixer.SpawnOrAttach saves the record only after the strand has started. Reword the comment on ran at verify.go:252 to say it counts the fixers whose strand was recorded as started, over every call, and reword the matching bullet under Design decisions in _lym/landing/summary.md the same way. A crash between a strand's start and the save of its record leaves that fixer uncounted; accept that. The fixture's fakeFixer saves a record for every spawn, so the expected counts 3 and 4 in run_test.go and reentry_test.go stay."
  - id: F3
    severity: NIT
    class: consistency
    location: internal/runplan/verifyreport.go:161
    origin: lens:code-affected-set
    summary: "RenderVerifyGateFailure's doc comment says the text has no word on who acts next, but the same comment and the code name the operator's way forward for a watchdog quit."
    fix: "Reword the comment's first sentence to: RenderVerifyGateFailure returns what failed in r, without the evaluation number, the re-prompt limit or the way forward to a fixer."
---

The diff makes the change the goal asks for.
The spent-ladder stop no longer carries the fixer sentence or the re-prompt count, and it says the fixers are spent and how many ran.
Both the first entry and the re-entry are tested.
`lym gate test ./internal/weaverengine ./internal/runplan ./internal/websterengine` ran tier0 with 1451 passed, 0 failed and 43 skipped.

Answers to the focus questions:

- **Failure shapes.** Weaver never sets `Entry`, `Hang` or `WatchdogWindow` on its report (`internal/weaverengine/strand.go:227`, `verify.go:230`), so those shapes cannot reach this stop.
  A dirty tree, a timeout, a failure that named no test and a single identity each render correctly.
  Many identities with a long hint do not: see F1.
- **Paths in `finishRun`.** One branch stops a spent ladder, and a first entry, a re-entry and a re-step all reach it.
  The count is right except after a failed spawn: see F2.
- **The whole reason.** The way forward that `stopReason` adds, to fix what the stop names and then re-step, agrees with a stopped row.
- **Tests.** The assertions on the opening and on the three promise phrases fail against the old text.
- **Comments.** `doc.go` and the comment on `verifyOutcome.Report` match the code.
  One comment in `runplan` does not: see F3.

### [MEDIUM] The card hint can push the log path out of the stop reason

**Location:** `internal/weaverengine/verify.go:254`

**Issue:** `stopReason` bounds the cause with `clipBytes`, which keeps the first 300 and the last 300 bytes of a text over 600 (`internal/weaverengine/run.go:54` and `clipBytes`).
`RenderVerifyGateFailure` writes the card hint after the log location (`internal/runplan/verifyreport.go:214`).
The hint's fixed text takes 47 bytes, and the log line takes about 100 in this worktree.
About 150 bytes of batch labels, some six labels, are then enough to push the start of the path into the dropped middle.
The goal asks to keep the log location, and the function's comment says it outlasts the bound.
The sizes are worked out from the code; the case was not run.
The existing test has one identity and no matching card, so it does not reach it.

### [LOW] The fixer count includes a fixer that never started

**Location:** `internal/weaverengine/run.go:837`

**Issue:** `finishRun` appends the fixer and saves the state before `runFixer` spawns it.
When `SpawnOrAttach` fails to start the strand, the row stops with that entry saved and no record on it.
The next call's `resumeFixers` marks the entry lost and keeps it.
Three fixers that ran and one failed spawn then read `4 ran`, while the goal asks for how many ran.

### [NIT] The new renderer's comment contradicts itself

**Location:** `internal/runplan/verifyreport.go:161`

**Issue:** The first sentence says the text holds "no word on who acts on it next".
The comment's last line says a watchdog quit names the operator's way forward, and the code writes one at line 200.
The dirty-tree text also tells the reader to commit or remove the paths.

## Rejected

- Identities in the middle of a long list are clipped: the bound makes this unavoidable, an ellipsis marks the cut, and the log path, once F1 is fixed, leads to the full list.
- A lost fixer that was retried counts as having run: its strand did start, and the change description states this rule.
