---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: "lens:code-correctness"
    location: internal/boardengine/replay.go:886
    summary: "A replayed clear of recur is refused when origin changed the chore's labels meanwhile, so the chore keeps filing tasks"
    fix: "In replayRun.changeEntry, right before r.store.settleChore(&incoming), restore the former type the merge emptied: when incoming.Recur is empty, incoming.RecurType is empty and IsChore(incoming.Kind, incoming.Labels) holds, set incoming.RecurType = origin.RecurType. settleChore then puts that type in place of the chore label and clears RecurType. Extend the comment above the call with that reason. origin is already a local of the function, and the store's Load settled it, so it holds the type."
  - id: F2
    severity: LOW
    class: design
    origin: "lens:code-correctness"
    location: internal/boardengine/recurschedule.go:96
    summary: "In a zone whose clock change skips midnight, a daily chore with recur_at files nothing that day and rewrites the board at every check"
    fix: "Hold a period's start as a calendar date in UTC. In recurPeriodStart, read at.Date() in at's own location and return time.Date(year, month, day, 0, 0, 0, 0, time.UTC). Drop the location parameter of recurKeyStart and parse and build its dates in time.UTC. Keep the location of lastRecurPeriodStart only for RecurFiledAt.In(location). Give recurTime.in a location parameter for the time.Date it returns, and pass now.Location() from recurOwed and nextRecurFiling. A chore with no recur_at already reads now in UTC, so its next filing stays the start itself. Update the docstrings that say a start is in at's or start's location."
  - id: F3
    severity: LOW
    class: design
    origin: "lens:code-correctness"
    location: internal/boardengine/recurschedule.go:254
    summary: "A chore whose stored recur or recur_at this build cannot read is listed with next 0001-01-01"
    fix: "In recurrenceOf, after next := nextRecurFiling(chore, now), return Recurrence{Text: text + \", next unknown\"} when next.IsZero(). Say in the docstrings of recurrenceOf and Recurrence.Next that Next is zero for a time this build cannot read too."
  - id: F4
    severity: LOW
    class: design
    origin: "lens:code-affected-set"
    location: internal/boardengine/intake.go:280
    summary: "Importing a GitHub issue labelled chore is now refused, and so is folding one into a task, where the label was dropped before"
    fix: "In importNote's switch over issue.Labels, make the first case `!vocab.Known(label), label == ChoreType`, so the label lands in dropped. In foldIssue's switch, add `label == ChoreType` to the case that appends to dropped, since a task target otherwise takes the label and checkChoreLabel refuses the write. The earlier foldIssue case already skips a label the target holds, so a chore keeps its own."
  - id: F5
    severity: LOW
    class: design
    origin: "lens:code-affected-set"
    location: internal/loomcli/raddlecontext.go:76
    summary: "A raddle part of type chore passes the proposal check, and the board refuses it only when the parts are filed"
    fix: "Set TypeLabels to a copy of vocabulary.Types without boardengine.ChoreType: slices.DeleteFunc(slices.Clone(vocabulary.Types), func(label string) bool { return label == boardengine.ChoreType }). Say in the function's docstring, which describes TypeLabels, that it leaves the chore type out. validType in internal/raddleparser/check.go is the only production reader of TypeLabels. The user and dossier types have the same older gap and are no part of this fix."
  - id: F6
    severity: LOW
    class: design
    origin: "lens:code-affected-set"
    location: internal/hubview/boardforms.go:362
    summary: "The hub view's type select offers chore, but no form of the page has a recur field, so the choice is always refused for a note that is no chore"
    fix: "In formBuilder.field, case \"type\", build the choices from b.view.Types without boardengine.ChoreType unless b.entry.Types holds it. Clone the list before filtering, so the view's own Types stays unchanged. An existing chore keeps its own type as the selected choice."
  - id: F7
    severity: LOW
    class: consistency
    origin: "lens:code-affected-set"
    location: internal/dobbyengine/loop.go:309
    summary: "The FileRecurring seam's comment still says a note owes the period at now, which is wrong for a chore with a chosen time"
    fix: "Reword the first sentence to: FileRecurring has the board file the task each recurring note owes at now, a note's own filing time read in now's location, and returns the tasks filed. Keep the two sentences after it."
  - id: F8
    severity: LOW
    class: consistency
    origin: "lens:code-affected-set"
    location: internal/boardcli/cli.go:874
    summary: "The help of lym board get names the envelope's other added keys but not recur_text and recur_next"
    fix: "Add to the Long text of the get command that a chore also carries \"recur_text\", its line, and \"recur_next\", its next filing in RFC 3339, left out while nothing will be filed. cli.go stands at its ratchet of 1415 lines in cmd/lym/filelength_test.go, so shorten or join lines in the same help text to keep the count. internal/helplint limits help text size; its limit was not read, so run the package's help test after the edit."
  - id: F9
    severity: LOW
    class: consistency
    origin: handler
    location: internal/boardengine/recur.go:132
    summary: "Three new docstrings name another function of the package, which the docstring rule of scribe:code-quality forbids"
    fix: "Reword each to say the rule and not the helper. recur.go:132, on recurDue: It owes none while the note is done, parked or waiting for its goal. chore.go:35, on settleChore: replace \"takes the type choreTaskType names\" with \"takes enhancement, or else the first type of the vocabulary that is not built in\". store.go:156, on the field now: drop the clause \"NewStore sets the wall clock\"."
---

The diff makes the change the amended entry asks for.
I found nothing that blocks it: one merge case to fix, and eight small ones.
`lym gate test` passed in tier0 for `internal/boardengine`, `internal/boardcli`, `internal/hubview`, `internal/heddleengine`, `internal/beamcli`, `cmd/lym`, `contracts/stencils`, `internal/configcli` and `internal/dobbyengine`.
I ran no higher tier.

### [MEDIUM] F1: A replayed clear of recur is refused when origin changed the labels

**Location:** `internal/boardengine/replay.go:886`
**Issue:** The case needs two machines.
Origin adds a module label to a chore, so it holds `[chore, board]`, while a local commit clears `recur`, so it holds `[bug]` with no `recur` and no `recur_type`.
The merge keeps origin's labels, since both sides changed them, and takes the empty `recur` and `recur_type` from the commit.
`settleChore` then finds the chore label with no type to restore (`chore.go:47-57`), and `checkChoreLabel` refuses the entry.
The whole change is dropped, and the chore goes on filing released tasks.
Before this diff `recur` merged as a field of its own, so the clear landed.
The refusal is reported, so nothing is lost silently.

### [LOW] F2: A skipped midnight breaks the local period

**Location:** `internal/boardengine/recurschedule.go:96`
**Issue:** `recurPeriodStart` builds local midnight with `time.Date`.
In America/Santiago, midnight of 2026-09-06 does not exist, and Go returns 23:00 on the 5th.
For a daily chore at `06:00`, the period then reads as the 5th but starts after the last filed start, so `recurOwed` owes the key `20260905` again.
`fileRecurringTask` finds that slug taken, stamps the same key and writes the board, at each check for the rest of the day.
The task for the 6th is never filed.
Zones that change the clock at 02:00 or 03:00, such as Norway's, are not affected.

### [LOW] F3: An unreadable filing time shows as year 1

**Location:** `internal/boardengine/recurschedule.go:254`
**Issue:** `nextRecurFiling` returns the zero time for a `recur` or `recur_at` this build cannot read, as a newer build may have stored.
`recurrenceOf` formats that time without a check, so the listing, the README and the hub view print `next 0001-01-01`.

### [LOW] F4: Issues labelled chore are refused at import

**Location:** `internal/boardengine/intake.go:280`
**Issue:** `chore` was an unknown label on a default hub, so `importNote` dropped it.
It is now a type label.
An issue with `bug` and `chore` is refused for carrying two types, and one with `chore` alone is refused for having no `recur`, which an import cannot set.
`foldIssue` drops type labels only for a note, so folding such an issue into a task is refused too.
Passing `labels` works around the import, but not the fold.

### [LOW] F5: A raddle part can be given the type chore

**Location:** `internal/loomcli/raddlecontext.go:76`
**Issue:** `validType` accepts every board type but `sketch`, and the board refuses `chore` on a task.
A proposal with such a part passes its check and fails at filing.
The `user` and `dossier` types have had this gap already.

### [LOW] F6: The hub view offers a type its form cannot complete

**Location:** `internal/hubview/boardforms.go:362`
**Issue:** The type select lists every type of the view.
Choosing `chore` for a new or ordinary note is refused with an instruction to set `recur`, and the page has no such field.

### [LOW] F7: A stale seam comment

**Location:** `internal/dobbyengine/loop.go:309`
**Issue:** The comment says each note "owes the period at now".
A chore with a chosen time can owe an earlier period, as the test row `Weekly_MissedTimeOfTheWeekBeforeIsMadeUp` shows.
The diff corrected the matching comment in `internal/beamcli/dobbyintake.go`.

### [LOW] F8: The get help leaves out the two new keys

**Location:** `internal/boardcli/cli.go:874`
**Issue:** The amended entry has `lym board get` return the chosen time and the next filing.
The code does, but the command's help names `owner_machine`, `members` and `discussed` and neither new key.

### [LOW] F9: Docstrings that name other functions

**Location:** `internal/boardengine/recur.go:132`
**Issue:** The docstrings of `recurDue` and `settleChore` point to `recurHeld` and `choreTaskType` for their rule, and the comment on the store's `now` field names `NewStore`.
The rule allows only the symbol itself, its signature, a type's members and the standard library, so a reader gets the rule from the text itself.

## Rejected

- **A changed time should file at the next chosen time in the same period:** the entry also says a change files nothing for a period that already has its task, and the code follows that clause (`Weekly_ANewTimeWaitsForAPeriodWithNoTask`).
- **`docs/overview.md:3114` and `:3141` list no chore among what triage skips (lens code-affected-set):** the lists left out recurring notes before this diff, and line 566 of the same document states the rule.
- **A moved chore shows `last 2026w51` and no date:** no date was stored for that filing, and the entry asks for one from a filing on.
- **A note of type `user` with `recur` becomes a chore whose task is always refused:** the same note was refused at filing before this diff, for the same label.
- **A chore that is unparked makes up its last missed time at once:** a chore with no chosen time also files at the first check after its park is lifted, so the two agree.
- **The README shows chosen times with no zone, beside a render time in UTC:** the entry gives that exact form, and the time is local to the filing machine by its own words.
- **A hub with a type of its own that starts with C fails to load its board config:** this is how the `user` and `dossier` types treat the clash, as the entry asks.
- **Entries read with no vocabulary keep the old label until the next write:** triage and the tidy re-check judge by `recur`, so neither takes a chore for an ordinary note.
