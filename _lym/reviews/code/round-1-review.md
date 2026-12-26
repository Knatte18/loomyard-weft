---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    location: internal/boardengine/dossier.go#checkDossierLabel
    origin: lens:code-correctness
    summary: "A dossier becomes a task or project when the same write swaps its dossier label for another type, because the check reads only the incoming labels."
    fix: "In internal/boardengine/dossier.go give checkDossierLabel a second parameter `prior *Task`. Keep the early return for a note. For a task or a project, refuse when t.Labels holds DossierType, or when prior is non-nil and IsDossier(prior.Kind, prior.Labels). Reword the refusal so it is true in both cases, for example that the entry is a dossier or carries its label, and keep its way forward as it is. In internal/boardengine/labels.go pass validateLabels' own `prior` in the call, and say in the docstrings of both functions that a dossier stays a note whatever labels the write gives it. Add one row to the table in internal/boardengine/labels_test.go beside `dossier label on a task promoted from a dossier`: a KindTask with recipe darn and labels [bug], prior a KindNote with labels [DossierType], expecting the text `file a task or a project of its own`."
  - id: F2
    severity: LOW
    class: design
    location: internal/battencli/startguard.go#readStoredRecordStartRefusal
    origin: lens:code-correctness
    summary: "Nothing refuses `lym batten run` on a dossier that has no batten status file: the start guard passes it, and Board.ClaimRunStart returns claimed true while it writes nothing."
    fix: "In internal/battencli/startguard.go, in readStoredRecordStartRefusal, right after `entry := tasks[index]`, return a startRefusal when boardengine.IsDossier(entry.Kind, entry.Labels). Its text says that the slug is a dossier, which never runs, and gives as the way forward filing a task or a project of its own with `lym board upsert`, whose body holds the dossier's conclusion and names the dossier. boardengine is already imported there and IsDossier is exported. Name the case in the docstrings of that function, of the StoredRecord field and of startGuard.refuse. Leave ClaimRunStart as it is: a false claim there prints a refusal about a draft."
  - id: F3
    severity: LOW
    class: design
    location: internal/loomcli/darnwiring.go#wireDarn
    origin: lens:code-correctness
    summary: "A groundwork run on an entry labelled bug is told to commit nothing and also to add a red-first test, and the red-first gate then holds its handoff, since an empty diff is not exempt."
    fix: "In wireDarn in internal/loomcli/darnwiring.go let darn.dossier switch the bug rule off, since such a run lands no fix. Set the DarnInputs field as `BugEntry: !cfg.Dossier && slices.Contains(labels, gateslot.BugLabel)`. Beside the assignment of c.env.DarnTable, when cfg.Dossier is true, set c.env.EntryLabels to a func returning nil, nil. The red-first gate is the only reader of that Env field (internal/shedrecipe/entries_gate.go, resolveRedFirstGate), and it passes an entry with no bug label. c.env is built before wireDarn runs (internal/loomcli/wiring.go:772 and :1127). Say in wireDarn's docstring that a run that ends as a dossier has no red-first check. Put the change in darnwiring.go, since wiring.go is at its file-length ratchet."
  - id: F4
    severity: LOW
    class: consistency
    location: contracts/stencils/darn/darn-template-write.md:69
    origin: lens:code-affected-set
    summary: "Three stop steps call the change description `your one output file`, which is false on a groundwork run, whose dossier passage has every stop write the report file too."
    fix: "Drop the words `, your one output file,` from the three sentences that open `Write the change description`: contracts/stencils/darn/darn-template-write.md lines 69 and 73, and contracts/stencils/darn/darn-fragment-measurements.md line 30. Each then reads `Write the change description as a stop report ...`, or `as the stop report ...` on line 73. Change nothing else in them: which files a run writes is already said by Step 5 and by darn-fragment-dossier.md. No Go file under internal, contracts or cmd quotes the phrase for this prompt."
  - id: F5
    severity: LOW
    class: consistency
    location: internal/dobbyengine/template.yaml:8
    origin: lens:code-affected-set
    summary: "The comments of beam.land_notice and beam.orch_wake_batched list the lines sent whatever the setting reads, and those that always wake the orch, without the dossier line that rememberRuns now sends."
    fix: "Name the line of a run that ended as a dossier in four places. In internal/dobbyengine/template.yaml line 8 (land_notice), add it to the exception `bar a motif run's` and to the closing list of lines that go whatever the setting reads. In line 22 of that file (orch_wake_batched), add it beside `a motif run's Sketch line`. Add it to the second comment line of LandNoticeKey in internal/dobbyengine/config.go and in internal/beamsetting/beamsetting.go."
  - id: F6
    severity: LOW
    class: consistency
    location: internal/boardengine/doc.go:636
    origin: lens:code-correctness
    summary: "The package doc says a dependent waits until the dossier is closed done or removed, but Dependencies.metBelow meets a dependency on a note only for a done operator step."
    fix: "In internal/boardengine/doc.go change the last sentence of the `# Dossier` section to say that an entry that depends on a dossier waits until the dossier is off the board. Closing it done ends the wait only once a prune removes the entry. Leave dependency.go as it is, since it treats a Sketch the same way."
  - id: F7
    severity: NIT
    class: consistency
    location: internal/loomshed/dossierfile.go#Call
    origin: lens:code-correctness
    summary: "The halt over a board refusal always says to restore the entry as an open task, which does not help when MakeDossier refused an invalid write, such as a label no longer in board.yaml."
    fix: "In internal/loomshed/dossierfile.go, in the ErrDossierRefused branch of Call, reword the way forward to cover both causes: fix what the refusal names, or for an entry that is absent or done restore it as an open task with \"lym board upsert\" or \"lym board set-status\", then run \"lym loom resume\". Keep the words `way forward:` and the report's path, which the ABoardRefusal row of internal/loomshed/dossierfile_test.go checks."
  - id: F8
    severity: NIT
    class: consistency
    location: internal/fabriccli/roleguard.go:232
    origin: lens:code-affected-set
    summary: "Two docstrings still say `a research or driver run` for the bench-pair admission, though benchPairProfiles now lists groundwork too."
    fix: "In internal/fabriccli/roleguard.go change `a research or driver run` to `a research, groundwork or driver run` in the docstring of injectedPathsAreOwn (line 232) and of sandboxedRoleRefusal (line 345), keeping each line under 120 characters."
---

The diff builds every point of the record's goal, and I found nothing that blocks it.
A groundwork run reaches Dossier-File, its entry becomes a dossier with the whole report, and no later row turns it back.
The findings are one gap in the guard that keeps a dossier a note, two edge cases, and wording the change left stale.

What this rests on: reading, plus one gate run.
`lym gate test` over `internal/boardengine`, `internal/loomshed`, `internal/darnengine`, `internal/loomrecipe` and `internal/dobbyengine`
passed in tier0 with 3766 passed, 0 failed and 12 skipped.
No higher tier was run, and no whole groundwork run was driven.
The three forks were spawned before the reading manifest of step 1 was written, so they worked from the inherited context without it.

### [MEDIUM] A dossier can be made a task by swapping its label

**Location:** internal/boardengine/dossier.go#checkDossierLabel

**Issue:** The check returns nil unless the incoming entry carries the dossier label.
An upsert of a dossier with `"kind":"task","labels":["bug"]` therefore passes, and the task keeps the whole report as its body.
The goal says a yes gives an entry of its own that never holds the whole report,
and `internal/boardengine/doc.go` says a write that makes a dossier a task or a project is refused.
`validateLabels` already holds the prior entry, and passes it only to `checkSketchLabel`.

### [LOW] A dossier's slug can still be started

**Location:** internal/battencli/startguard.go#readStoredRecordStartRefusal

**Issue:** The start guard refuses drafts, grouping projects, raddle entries and entries missing a stored record, but no dossier.
`ClaimRunStart` starts from `claimed = true`, and `writeRunStatus` returns before it judges a dossier, so the start goes on with no run status on the board.
The finished run's batten status normally stands in the way, so this takes a prime without that record.
Other notes can be started the same way and could before this change; the dossier is the one the docs say never runs.

### [LOW] The red-first gate holds a groundwork run on a bug entry

**Location:** internal/loomcli/darnwiring.go#wireDarn

**Issue:** `gateslot.ProseOnly` is false for an empty diff, so `redFirstGate.exempt` does not exempt a run that commits nothing by design.
The gate then holds the handoff until a commit or a parent's record lands, and a commit would make Dossier-File halt.
The prompt carries both the bug passage and the dossier passage, which contradict each other.
`lym board entry-types` gives groundwork to `research` entries, and the parent can lift the hold, so this is an edge case.

### [LOW] Stop steps name one output file where a groundwork run has two

**Location:** contracts/stencils/darn/darn-template-write.md:69

**Issue:** Two stop steps of the template and one of the measurements fragment say `your one output file`.
The dossier passage of the same prompt says every stop writes the report file too.
The session does not end without both files, so the cost is a contradiction the writer has to resolve.

### [LOW] The landing-notice settings do not mention the dossier line

**Location:** internal/dobbyengine/template.yaml:8

**Issue:** `rememberRuns` sends the dossier line whatever `beam.land_notice` reads, and as a hand-back that always wakes the orch.
The comments of both settings in the template, and of `LandNoticeKey` in two Go files, still list only the Sketch line and the empty landing.

### [LOW] The doc says closing a dossier done ends a wait on it

**Location:** internal/boardengine/doc.go:636

**Issue:** `metBelow` returns `isUserStep(entry) && isDone(entry)` for a note, so a done dossier still holds its dependents until a prune removes it.

### [NIT] The board-refusal halt gives one way forward for two causes

**Location:** internal/loomshed/dossierfile.go#Call

**Issue:** `MakeDossier` wraps an absent entry, a done entry and every `validateWrite` failure in `ErrDossierRefused`.
Restoring the entry does not help the last cause, though the halt's reason also carries the board's own error, which does name the remedy.

### [NIT] Two bench-pair docstrings leave out groundwork

**Location:** internal/fabriccli/roleguard.go:232

**Issue:** `benchPairProfiles` lists the groundwork profile, and the docstrings at lines 232 and 345 still name research and driver alone.

## Focus questions

- **End of a dossier run.** Holds.
  With the perch off, Describe is skipped to Dossier-File, and PR-Review and Finalize are skipped after it, which ends the run done.
  `childFinalized` asks for a Finalize that ended Done, so Land pulls and deploys nothing and prunes only done entries.
  `settleClaim` keeps an entry with no run status.
- **Every writer of a board entry.** `writeRunStatus` skips a dossier, `checkRecur` refuses one, and a promote keeps the label and is refused.
  The gap is F1. Deletion on a no is a plain remove, and F6 covers the dependency text.
- **Parity with the Sketch ending.** `endsAsDossier` stands beside `endsAsSketch` in `checkRunLocks`, and triage, sweep, tidy and the landing notice each treat both.
  Two places treat only the Sketch, and neither needs a change for the goal:
  `lym board list` groups Sketches last, and the hub view opens a new entry on the first type that is no Sketch.
- **Stated once and shared.** The line stands in `board-entry-types-spec.md` and the profile descriptions, as the record asks.
  Both profiles get `darn-fragment-study.md`, and the research prompt keeps the passage word for word.
- **The writer prompt.** F3 and F4 are the contradictions.
  A stale report is not filed: `MultiLLMProducer.Call` archives every output of the row before a fresh spawn, and a stop leaves the row Stuck before Dossier-File.
- **Halts of Dossier-File.** The goto to Darn-Write and the committed removal work as written, since `ChangedPaths` is a net diff from the merge base, or from the merged parent tip.
  The third is F7.
- **Existing hubs.** The reconcile adds the new template keys to an older profiles file.
  Until then a task naming `groundwork` gets the unknown-profile refusal, which lists the known profiles and the command that adds one.

## Rejected

- Fork code-correctness left the `dossier` record of `internal/viewcli/records.go` open: it is right.
  `single` returns without a record when the file is absent and the record names no row, so a run with no dossier lists none.
- A skipped Finalize counts as entered in `FinalizeEnteredByPair` and as a full run in `readLoomRecords`: no defect.
  The run has finished on this machine, and `finalizeDone` still reads false for it.
