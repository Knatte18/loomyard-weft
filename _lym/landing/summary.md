# digest.md of important events, wake and settle counts, note skip flag

Coming back after a night away, the operator had only the JSON-lines event record and a `lym report digest` that prints every event.
The orch could not see what each wake cost, or where `full` autonomy still stops and waits on it.
And triage at `full` assessed the same not-now notes again at every tick.
This change adds a readable digest file, the wake and settle figures, and a skip flag for notes.

## Important events and digest.md

- `hubevents.Important(event)` marks an event important from its kind, class and actor, so no writer sets the mark.
  - Always important: knock-off posts, landings, run starts, settles, triages, and any `lym-settle` class event.
  - Never important: chases, run notices, report mails, Slack posts, config changes, replay losses, intake starts and ends.
  - Any other kind, such as a board write, is important when the operator, the orch, an arbiter, a tackler or a piecer made it.
    It is routine when a lym program or a run's own agent made it.
    `agentname` gains `RoleArbiter`, `RoleTackler` and `RolePiecer` for this.
- `digest.md` stands in the Bolt checkout's root (`lymdirs.HubDigestFileName`).
  It holds the important events of the 24 hours up to the record's newest event, newest first, grouped by entry, each with its actor and why.
  - Every append renders it from the record it wrote and commits it with the record.
  - The hub-events replayer now claims `digest.md` too, and renders it again from the merged record in place of the commit's copy.
  - The window ends at the record's newest event, not at the wall clock.
    That keeps the file a function of the record alone, so two machines never render different files from the same record.
- A report flush's event now names the ids it reported: `hubevents.ReportFlushWhat` writes them and `hubevents.ReportFlushIDs` reads them back.

## Reports

- `lym report digest`:
  - It adds `deliveries`: per event class, the events that woke the orch, the batched ones, and the batched ones a flush reported.
  - A `lym-settle` event now shows among the choices with its actor and class.
  - `--important` shows only the important events.
  - `ComputeDigest` takes the new `importantOnly` argument.
- `lym report convergence` adds `orch_settles`, with one figure set per stop class.
  - It covers every settle record that handed a stop back to the parent, when a later history entry moved that stop on.
  - The figures are the count settled, how many took longer than `beam.halt_chase_min`, and the median settle time.
  - Settle time runs from the hand-back to the stamp of the next history entry, skipping batten's Run-Shed state entries.
  - The threshold is the prime worktree's `beam.halt_chase_min`.
    A finished run's worktree is gone when the report runs, so it cannot be read there.
  - Settle records are now read during run selection, so the convergence and timing reports share one read.

## Triage skip flag

- A board note gains `triage_skip` (`boardengine.TriageSkipKey`, `Task.TriageSkip`), the reason full autonomy's triage leaves it out.
  - Any session sets or clears it through `lym board upsert`.
  - It is stored trimmed, and dropped when the entry becomes a task or a project.
  - The replay merges it as a field, `lym board list` carries it, and `--text` shows it.
- The dobby's triage has new rules at the level where the settlement table gives the orch the making of darn tasks from triaged notes, which is `full`:
  - A note carrying the flag is not covered.
  - Bug, enhancement and feature notes are covered whatever `beam.triage_types` names.
  The level check goes through `stopclass.Decide` on the existing `darn-from-triage` row; at any other level triage is unchanged.
- `boardengine` exports `LabelBug`, `LabelEnhancement` and `LabelFeature`, and the report's landing kinds now use them.
- `BriefTask` moves from `store.go` into its own file, and `store.go`'s length ratchet entry drops to its new length.

## Design decisions

- The flag is open to any session, unlike `parked`, because the orch or a one-shot agent sets it when it assesses a note.
- `digest.md` is rendered by the event record's own append and replay paths, not by the board's README render.
  The board package imports `hubevents`, so the record cannot call back into the board's render path.
  It is still rendered mechanically on every append and replay, and committed with the record.
- The importance mark reads no event text, so a Slack post that names a held run is not important by itself.
  The operator's or the orch's board write behind a hold is.

## To check by hand

- `internal/hubevents/record.go`: an append now also commits `digest.md`.
  Check that a Bolt with git on commits both paths, and that the board's sync leaves no stray change behind.
- `internal/dobbyengine/intake_test.go`: an existing triage row's off-type note changed from `enhancement` to `docs`.
  An enhancement note at `full` is now covered.
- `internal/reportengine/orchsettles.go`: a hand-back whose next history entry has no stamp counts as unsettled and is left out.

## Merge danger

**Door:** one-way
**Blast radius:** hub
