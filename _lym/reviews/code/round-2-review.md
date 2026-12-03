---
verdict: APPROVED
findings:
  - id: F1
    carries: F5
    severity: MEDIUM
    class: decision
    location: internal/creelengine/peer_linux.go:52
    summary: Commit b10969489, which reads a reaped peer's EINVAL or ESRCH pidfd refusal as an exited peer, traces to neither part of the board entry, and the decision record still holds no Added after Discussion entry licensing it.
    fix: "Leave the code in place; the fixer makes no change for this finding. The run's parent rules on it. Choice one: accept it into this task's scope; it keeps TestDaemon_PeerGone/ARequestFromAPeerThatExitedAndWasReapedIsRefused passing on this machine's kernel, and the change description's section `Creel: a reaped peer` already names it. Choice two: keep it out; the parent files it as a board note for a new task, and this task removes commit b10969489's change to internal/creelengine/peer_linux.go and lives with TestDaemon_PeerGone failing here until that task lands."
prior:
  - id: F1
    status: resolved
    answer: Both stub scripts drop the `IFS= read -r line` and the second `box`, and their doc comments say nothing is typed. The tier 2 run of this tree passed TestIntegrationDriverBootstrap_ReturnsWithoutWaitingOnTheDriver and TestSmokeDriverStrand_ReentrantAcrossThreeBootstraps.
  - id: F2
    status: resolved
    answer: internal/shellguard/rows.go is 1044 lines and its ratchet entry is lowered to 1044, not raised. The orchcli, orchengine and shuttleengine entries equal their files' line counts, and the cmd/lym tier 0 run passed.
  - id: F3
    status: resolved
    answer: computedRmPattern in computedrm.go reads quoting and shell escapes per scope. Each command the finding named has a deny row, beside allow rows for later-command expansions, and TestRows_PatternsDenyAndAllow passed at tier 1.
  - id: F4
    status: resolved
    answer: LoadState moves a resuming state at -3 to the plugins step with ReloadTypedAt and Pending cleared, and every watcher read goes through LoadState. TestWatcher_ReloadRestartRetypesOnlyTheUnconfirmedStep drives the restart with a pending colour step, with id 0 and with id 77, and asserts only the plugins reload is queued.
  - id: F5
    status: open
    answer: Held by the parent, and no added entry settles it. Carried as F1.
  - id: F6
    status: resolved
    answer: "The resent subtest now compares the whole call list with slices.Equal. Each row names its own following calls: only the clear row follows with the plugins reload, which the base's uncounted colour queue stood in for."
  - id: F7
    status: resolved
    answer: typeInject validates a command inject before the idle check, journals an invalid one expired and reports it, so it no longer heads the queue. The creelengine doc and the change description say the same.
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
    answer: The probe pastes /reload-plugins, a slash command lym still types. Its doc comment and messages name it, and go vet of internal/shuttlecli passes. The tier 3 run needs a live Claude session and was not run.
---

### [MEDIUM] Reaped-peer pidfd change stays outside the recorded scope

**Location:** internal/creelengine/peer_linux.go:52

**Issue:** This carries round 1's F5, which is held by the run's parent.
The board entry asks for two changes: the session colour removal and the rm guard narrowing.
Commit b10969489 changes creel's peer check: an EINVAL or ESRCH answer to SO_PEERPIDFD now marks the peer as reaped.
That change traces to neither part of the entry, and the decision record still has no `Added after Discussion` entry that licenses or rejects it.
The change description names it in its own section, so it is no hidden departure, but only the parent can rule on its scope.

## Round notes

The round's focus entries were each reached:

- Stub drivers: neither stub script reads a typed line any more.
  A repository grep turns up no other stub waiting on a `/color` line, and the tier 2 driver tests pass on this tree.
- `rows.go` ratchet: 1044 lines against an entry lowered to 1044.
  `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` passed at tier 0.
- `computedRmPattern`: I read the rendered top-level and script-scope readings.
  The unit list takes a JSON-escaped backslash-newline through the `\\[\\"n]` arm.
  A double-quoted argument with a quote, `;`, `|` or `&` before the expansion matches through `expandingOpen`.
  An escaped-quote double-quoted script reads through its own string pattern.
  Each case has a deny row, and the allow rows pin the later-command cases; all passed at tier 1.
  The row comment, `docs/overview.md:761` and the change description's rm guard section match that behaviour.
  An independent probe of further payloads through the rendered hook could not run.
  Claude Code's own removal safety check refused the probe command, because its text held an `rm` inside a `-c` script.
- Reload cursor: the -3 normalisation sits in `LoadState`, and every watcher read goes through it.
  Two subtests drive a restart over a pending colour step, one with no id and one with an id.
  Both assert the plugins reload is the one call and the step is `ReloadStepPlugins`.
- `TestWatcher_RestartUnlandedInjectionResendsOnce`: the check is exact again, through `slices.Equal`, with per-row follow-up calls.
- `typeInject`: an out-of-set command is journaled expired on the first probe that reaches it, before any idle wait, and is never requeued.
