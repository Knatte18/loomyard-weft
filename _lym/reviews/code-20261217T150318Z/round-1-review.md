---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/tendercli/deps.go#revivePending
    summary: "A stopped notice mailed to an orch reads as a pending revive inject, so every later hub revive reports that orch `pending` and never gives it the carry-on line"
    fix: "In internal/creelengine/log.go add an exported predicate beside RecordsPost, such as `func (entry LogEntry) RecordsInject() bool`, which returns `entry.Event == eventPosted && entry.Kind == kindInject` (both constants are unexported in creelengine, and logEntryFor in fold.go sets Kind on every posted entry). In internal/tendercli/deps.go revivePending, mark an id pending only when `entry.RecordsInject()` holds, instead of on every `postedEvent`, and say in its doc comment that a posted mail is no inject. In internal/tendercli/deps_test.go TestRevivePending set `Kind: \"inject\"` on the shared `posted` entry, and add one row with a posted entry of `Kind: \"mail\"` and no outcome that wants false. Keep the `postedEvent` constant only if stopped_integration_test.go or other code still uses it."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/tendercli/stopped.go:57
    summary: "tellParent starts the walk at the run's own pair, so a notice of a beam member skips the beam's orch while that orch is held but reads down, and goes to an orch above it"
    fix: "Add a notifier to internal/orchcli/notify.go, such as `NotifyAskerHalt(location *lymcwd.Location, program string, tags creelengine.PostTags, line string) (bool, error)`, that calls postNotice with the empty signer slug, the given tags, the line from `WithRunAutonomy(location, location.WorktreeName, line)` and the orch lookup `askerOrchStrand(location, OrchLive)`. That lookup starts at the recorded parent for a pair and at the beam itself for a beam's own sessions. Call it from tellParent in internal/tendercli/stopped.go in place of NotifyRunFromHalt, keeping the Topic and Run tags. Reword tellParent's doc comment, which says the walk goes up from the session's pair. Cover it with one entry in the `notices` table of TestNotifyHalt_CarriesTheRunsAutonomy in internal/orchcli/notifyhalt_integration_test.go, which already holds a beam orch by its reed state with no live session, and extend that test's two expected lists to match."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/tenderengine/stopped.go#sendStop
    summary: "Every send error but a draft or an unlanded line gets the step `close any menu open in its pane, leave its input box empty and stop typing there`, which is wrong for a gate hold, a too-short pane and a failed capture or run lookup"
    fix: "In sendStop choose the step by cause. Keep `clear the text in its pane's input box` for ErrSubmissionNotLanded and busy.Draft, and add shuttleengine.ErrSentTextInDraft and shuttleengine.ErrForeignBoxText, which also mean text in the box. Use `close the menu open in its pane` for busy.NoInputBox and shuttleengine.ErrRewindPickerOpen. For every other error use a neutral step such as `wait for or clear the cause the reason names`, which fits the gate hold, the operator-typing hold, the too-short pane and a lookup or capture failure. Each step still ends with `then run lym tender revive <slug>`. All four shuttleengine names are exported. The existing TestRevive expectations for the draft and the unlanded line stay as they are."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/tenderengine/stopped.go#stateWayOut
    summary: "An interactive session that waits for the operator, such as the PR-Review session between turns, reads asking (awaiting-input) and tells the orch to answer it or have it carry on with `lym creel post`"
    fix: "In stateWayOut give every SessionAsking state one way out, that the operator answers in the session's pane, and keep the `lym creel post` way out for SessionIdleStalled alone. Only an Interactive spec produces awaiting-input (judgeTurnEnd in internal/shuttleengine/sessionstate.go), and the interactive specs read are operator-facing (internal/landingshed/prsession.go, internal/operatoragent/spec.go, internal/samplerengine/spec.go). Word the text so it fits both causes, such as `the operator answers it in its pane`, and update the `asker` row's expected WayOut in TestRevive if the text changes. In _lym/landing/summary.md limit the `lym creel post` bullet to a session that ended its turn unfinished, and give a session that waits on the operator the answer-in-its-pane step."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/tendercli/stopped.go:55
    summary: "For a line that did not land, the notice carries up to 15 raw lines of the session's pane between the reason and the way out"
    fix: "In tellParent put only the first line of the reason in the mail, with `reason, _, _ := strings.Cut(stop.Reason, \"\\n\")`, and leave StoppedSession.Reason and the not_landed note whole in the verb's report. withPaneTail in internal/shuttleengine/send.go puts the pane text after the first newline, so the way out then stays on the mail's first line."
  - id: F6
    severity: LOW
    class: scope
    origin: handler
    location: internal/tendercli/stopped_integration_test.go#TestTellParents_MailsTheOrchAboveTheRun
    summary: "No test fails when a revive stops telling the parent, since the one mail test calls tellParents directly and nothing drives reviveAndTell"
    fix: "Drive the told half of this test through reviveAndTell instead of tellParents, with a tenderengine.Deps whose RecordPath is a file in t.TempDir() (pauserecord.Read answers an empty record for an absent file) and whose one Pair embeds the package's own shuttlePair for pairSlug and overrides Sessions and State to list one session reading idle-stalled (no-output). Assert the returned report's ParentTold and the posted subject with the reason and way out that state gives. Unverified: that an embedded zero-valued shuttlePair with only Slug, Sessions and State overridden is enough for this path, and that the changed test fails once reviveAndTell no longer calls tellParents; check both by running it."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/tenderengine/doc.go:73
    summary: "The doc lists which sessions are no stop but omits the idle-fresh, dead and unknown ones that stateWayOut also leaves out, as does the change description"
    fix: "In the Revive section of internal/tenderengine/doc.go extend the sentence at line 73 so it also names a session that has had no turn since its start or clear, one whose process is gone, and one whose state is unsettled; these stay under `skipped` with the state read. Add the same to the `Busy and finished sessions` bullet under `## Design decisions` in _lym/landing/summary.md."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/runnotice.go#apiErrorNoticeDue
    summary: "The comments say the first sight of an API-error episode `revives and notices nothing`, but that revive now mails the orch about each session it leaves stopped"
    fix: "In apiErrorNoticeDue's doc comment say that the first sight revives and sends no run notice of the dobby's own. In the ReviveAPIError field comment of RunNoticeDeps in the same file add that the revive may itself tell the orch of a session it leaves stopped."
---

The diff builds what the entry asks for: revive's guard is untouched, it types nothing new into a stopped pane, and it names each stop with a way out.
The new mail breaks the orch's own revive, though, and some notices carry a wrong step or can reach the wrong orch.
I ran `lym gate test ./internal/tenderengine ./internal/tendercli` at tier 0 and `lym gate test --tier 1 ./internal/tendercli`.
Both passed with no failure; tier 0 skipped 9 tests.
The findings below come from reading the code; I did not reproduce them in a run.

### [BLOCKING] A stopped notice blocks the orch's own revive

**Location:** `internal/tendercli/deps.go#revivePending`

**Issue:** `RevivePending` reads creel's log from `<shortname>:TENDER` to the orch, and `revivePending` marks every `posted` entry pending until an injected, unconfirmed or expired event follows.
Until this diff tender sent the orch only injects.
Now `tellParent` posts mail under the same name, and creel journals mail with the same `posted` event.
Mail gets none of those three outcomes, so the entry stays pending for as long as the log holds it.
`reviveOneOrch` then answers `pending` and injects nothing.
Case: a revive leaves a writer stopped and mails `ly:orch`, the orch later stalls on an API error, and `lym tender revive` no longer gives it its line.
That is an unseen stop of the orch itself.
The diff's own integration test shows the notice as a `posted` entry from tender to the orch.

### [MEDIUM] The notice can skip the run's own parent orch

**Location:** `internal/tendercli/stopped.go:57`

**Issue:** `NotifyRunFromHalt` serves a run whose pair is absent, and its walk starts at the worktree it is given.
`orchroute.Destination` keeps mail at a held orch that reads down only for that start worktree; every worktree further up must read live.
Here the start is the task's pair, so a beam orch that is held but reads down is passed over, and `parent_told` still reads true.
Batten uses `NotifyParentHalt` for a present pair, so its notices of the same run stay with the beam's orch.

### [MEDIUM] The way out is wrong for several refused sends

**Location:** `internal/tenderengine/stopped.go#sendStop`

**Issue:** `SendConditioned` also refuses while the run's gate evaluates, when the pane is too short, and when the capture or the run lookup fails.
All of these get the step about menus, the input box and typing.
Following it changes nothing, and the next `lym tender revive` is refused again.
The goal asks for the way out, and here the report names one that is not.

### [MEDIUM] A session waiting for the operator is handed to the orch to answer

**Location:** `internal/tenderengine/stopped.go#stateWayOut`

**Issue:** The PR-Review session is interactive and declares no output files, so each finished turn reads asking (awaiting-input).
A revive that covers its pair tells the orch to answer the question or tell the session to carry on with `lym creel post`.
That answer is the operator's, so the notice points the orch at a step that is not its own.

### [LOW] The notice of an unlanded line carries raw pane text

**Location:** `internal/tendercli/stopped.go:55`

**Issue:** The error of an unlanded send ends with the pane's last lines, and `tellParent` puts the whole error before the way out.
The orch gets a multi-line mail signed by lym with session text inside it, and the step it needs comes last.

### [LOW] Nothing tests that a revive tells the parent

**Location:** `internal/tendercli/stopped_integration_test.go#TestTellParents_MailsTheOrchAboveTheRun`

**Issue:** The test calls `tellParents` with a hand-built stop.
Replacing `reviveAndTell` with a plain `tenderengine.Revive` in either caller brings back the reported bug, and every test still passes.

### [LOW] The docs leave out three session states that are not listed

**Location:** `internal/tenderengine/doc.go:73`

**Issue:** `stateWayOut` gives no way out for idle-fresh, dead and unknown sessions.
The package doc and the change description name only the other exclusions, so a reader takes the `stopped` list as fuller than it is.

### [LOW] The dobby's comments no longer describe its first revive

**Location:** `internal/dobbyengine/runnotice.go#apiErrorNoticeDue`

**Issue:** The dobby's automatic revive goes through `ReviveStalled`, which now mails the orch at the first sight of an episode.
The comments there still say that nothing is noticed then.

## Rejected

- A `dead` session is skipped with no way out and no mail (lens code-scope): `Sessions()` lists only strands reed reports live, and reed reads a strand as live only while its engine runs in its pane, so this is at most a race; the doc side is in F7.
- An idle-fresh session should be listed as stopped (lens code-correctness, first option): the state also covers a session still starting, so listing it would report healthy starts; only the missing words are kept, in F7.
