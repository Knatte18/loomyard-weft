---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    location: docs/research/kwinplace-no-use-followup-7ae50c.md:5
    summary: The preamble's commit names main's tip at the time of the run, though the report itself says the commit the trial ran against was not recorded, so the field breaks PATTERN-research-preamble's rule that a commit the sources do not give is written unknown.
    fix: "In docs/research/kwinplace-no-use-followup-7ae50c.md, change line 5 from `commit: aab74a8da` to `commit: unknown`. Rewrite line 25 so it no longer says the `commit` field holds main's tip, e.g. `The checkout's head was not recorded; main's tip at the time of the run was aab74a8da.` Keep that second clause only if its source holds the time of the run: unverified, since the operator's pasted reply was not readable from this worktree (creel's log shows no bodies), and aab74a8da was main's tip only from 21:07 to 21:36 on 2026-12-11 (git log of origin/main). Drop the clause if the run's time is not on record. Make the same change to the second bullet under `## Design decisions` in _lym/landing/summary.md."
  - id: F2
    severity: MEDIUM
    class: consistency
    location: docs/research/kwinplace-no-use-followup-7ae50c.md:9
    summary: The outcome states the study's own result and that trial 2 is not yet made, where the research index defines outcome as what was done because of the study; it also does not carry the ruling that deferred trial 2 to a user note.
    fix: "Replace the outcome text on line 9 of docs/research/kwinplace-no-use-followup-7ae50c.md with `open; nothing has yet acted on the study, and its retile trial on the domain-user machine is deferred to the user note kwinplace-retile-trial.` and replace the outcome line of the new entry in docs/research/README.md (line 400) with the same text after `Outcome: `. The status `open` stays, as the README's rule for a new study asks; the trial-1 result stays in the report body and the index entry's description."
  - id: F3
    severity: LOW
    class: consistency
    location: docs/research/kwinplace-no-use-followup-7ae50c.md:47
    summary: "\"It is deferred to a separate trial, `kwinplace-retile-trial`\" does not say what `kwinplace-retile-trial` is, so a reader cannot tell where the deferred trial is tracked."
    fix: "On line 47 of docs/research/kwinplace-no-use-followup-7ae50c.md, write `It is deferred to the user note `kwinplace-retile-trial`.` in place of the current sentence, following the index's own practice of naming notes by slug (as the bug-hunt entries do). In _lym/landing/summary.md, change the first `## Design decisions` bullet's `deferred to a separate trial, `kwinplace-retile-trial`` to `deferred to the user note `kwinplace-retile-trial``."
  - id: F4
    severity: LOW
    class: consistency
    location: _lym/landing/summary.md:12
    summary: The change description says the deferral of trial 2 is a correction the written requirements do not yet hold, but the decision record now holds it as the parent's Added after Discussion entry.
    fix: "In _lym/landing/summary.md, replace the sentence `This is a correction that the written requirements do not yet hold.` with `The parent ruled this on 2026-12-13, at the operator's word, in the decision record's entry \"Trial 2 is out of this run\".`"
  - id: F5
    severity: NIT
    class: consistency
    location: docs/research/README.md:399
    summary: The new index entry sits out of the reed section's alphabetical order, between tmux-control-mode-probe and typing-lag, and its outcome writes the host as Neve where the report and the recordings write neve.
    fix: "In docs/research/README.md, move the two lines of the kwinplace-no-use-followup-7ae50c entry to the top of the `## reed — panes and Claude Code hooks` list, before psmux-tui-behavior.md, and write `neve` in lower case in its outcome line (if F2's text replaces that line, the host no longer appears there)."
---

### [BLOCKING] The preamble's commit is stated more firmly than the record supports

**Location:** docs/research/kwinplace-no-use-followup-7ae50c.md:5

**Issue:** The README's `## The report preamble` defines `commit` as the `main` commit the study read or ran against, and says that a field the sources do not give is written `unknown`.
PATTERN-research-preamble repeats this: `commit` is a hex commit, `unknown` where the sources do not give it.
The report says on line 25 that the checkout's own head was not recorded.
So the sources do not give the commit the trial ran against, and `aab74a8da` is a stand-in for it.
Main's tip at the time of the run is a different fact from the checkout's head, since the checkout may have been behind.
The time of the run that picks `aab74a8da` out is not in anything I could read: aab74a8da was main's tip for only 29 minutes on 2026-12-11, and the record does not hold the paste.
The `date` of 2026-12-11 is consistent with that window and with the ruling's 44-hour wait before 2026-12-13, so I raise nothing against it.

### [MEDIUM] The outcome records a result, not what was done because of the study

**Location:** docs/research/kwinplace-no-use-followup-7ae50c.md:9

**Issue:** The index defines `outcome` as what was done because of the study.
Nothing has acted on this study yet. Instead, the outcome reports the trial's result and that the retile trial is not yet made.
`status: open` is right: the ruling closes the run on trial 1 without acting on, declining or replacing the study.
`not yet made` is true, but it reads as pending within this study, while the ruling moved trial 2 out of this run and into the user note `kwinplace-retile-trial`.
Neither the preamble nor the index entry tells a reader where the deferred trial went.

### [LOW] The deferred trial's slug is not said to be a note

**Location:** docs/research/kwinplace-no-use-followup-7ae50c.md:47

**Issue:** The ruling defers trial 2 to the user note `kwinplace-retile-trial`.
The report calls it "a separate trial" and gives the slug with no kind, so a reader may take the slug for the trial's name and not know to look for a note.
The report does not depart from the ruling on the machine.
It names the domain-user machine through issue #445, as the Goal does, and leaves out the host name `osl46`, which the ruling gives.
I raise no finding on that omission.

### [LOW] The change description calls a recorded ruling unrecorded

**Location:** _lym/landing/summary.md:12

**Issue:** The decision record's `## Decisions` holds "Added after Discussion (parent, 2026-12-13): Trial 2 is out of this run".
The summary's claim that the written requirements do not yet hold the correction is therefore false.
A reader of the summary would take the deferral for an unrecorded deviation.

### [NIT] Index order and host-name case

**Location:** docs/research/README.md:399

**Issue:** The other reed entries are in alphabetical order (psmux, reed-hooks, tmux-control-mode-probe, typing-lag), and the new entry breaks that order.
The index outcome writes `Neve`, while the report, the summary and the recording directories (`neve-query`, `neve-kscreen`) write `neve`.

## Checked and sound

- Trial 1's conclusion holds.
  `TestContract_TheRealKWinAnswersAsRecorded` runs the query script through `busOnly`, whose `exec` fails every `journalctlProgram` call.
  In `readReport` (internal/kwinplace/runner.go), a failed journalctl with no report channel returns the error at once.
  With a channel, the journal is dropped, and only `reports.Lines` can end the wait.
  `reportInbox` is filled only by the exported `Report` method, which `query.js` reaches through `callDBus`.
  A pass therefore shows that the report arrived over the session bus.
  The report limits the claim to "on this desktop" and says outright that nothing shows the channel works for the domain user, so it stays within one passing run.
- The quoted command matches the Goal's.
  The quoted output is self-consistent: 1 passed, 0 failed and 0 skipped, matching the summary.
  The note about the omitted log path is an honest disclosure.
- `b650d953c` is the commit that landed the session-bus back channel ("kwinplace: send script reports over the session bus, not the journal", Closes #445), and it is in the review base.
- The `by` field follows the index's rule.
  Every preamble field is present, and no extra field is added.
- One commit is in the range, with no trailers needed.
  The diff changes docs only, so the `two-way` door and `docs` blast radius in the summary hold.
