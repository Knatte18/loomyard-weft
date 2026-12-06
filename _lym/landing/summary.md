# Keep arbiter rulings on the run, never as board notes

An arbiter that rules a review finding on its own call, once a task's scope has closed, used to file a board note titled `Decision for <slug>: <the whole ruling>`.
Those notes held no work: each recorded one call on one running run, and someone had to delete them by hand after the run landed.
This change keeps every such call on the run itself and puts only real follow-up work on the board.

## What changes

- **Rulings live in the decision record.**
  The record gains an optional, Go-written `## Rulings` section, added last in the record on the first ruling.
  Each ruling is a marker-delimited block (`<!-- lym:ruling <id> -->`) naming who ruled, the day, the finding, the review round and the call.
  `discussionparser.WriteRuling` writes a block, rewriting the block of the same ID, and `RulingLines` reads the blocks back.
  `IdentityText` strips the blocks, and the heading once no block is left, so a review re-entry or the drift snapshot sees a record that only gained rulings as unchanged.
  The citation scan skips the section.
- **The arbiter call records its rulings there.**
  `shedarbiter.Call.SettleRulings` replaces `RulingNotes`: a resume's rulings go through the new `Deps.RecordRulings` seam, which `loomcli` wires to a write under the run's decision lock and a commit of the record alone.
  Both the driver's seam and `lym loom arbiter` take this path.
  A ruling's ID and its follow-up note's slug come from the task, row, round and finding, so a relaunched arbiter rewrites the same block and note.
- **Only follow-up work reaches the board.**
  A verdict's `follow_up` is now a mapping of `title`, `body` and module `labels`; the verdict reader refuses one that lacks any of them.
  Each follow-up is filed as an ordinary note titled by the work, typed `enhancement`, carrying the named module labels, and placed in the project of the run's own board entry.
  `sheddriver.ArbiterNote` gains `Labels` and `InTaskProject`, and the board filer reads the task's project at filing time.
- **The parent's closed-scope calls take the same route.**
  A new verb, `lym loom decision rule <slug> --by parent|operator --call … [--finding …] [--follow-up …]`, writes the parent's or operator's ruling into the same section and commits it.
  It refuses while the scope is still open, naming `lym loom decision add`, and takes the callers `add` takes.
  The closed-scope way forward of `decision add`, the Bouncer's closed-scope escalation notice and the Darn-Write stop's way forward now name this verb, and name a note in the task's project only for work the run does not do.
- **The landing keeps the record.**
  `landingshed.Deps` gains a `Rulings` seam; Finalize and PR-Review append its `## Rulings` section after the regression check, listing every ruling block of the record.
- **Texts.**
  The arbiter prompt, the darn writer's prompt and its measurement fragments, the parent directive, the orch role and its run-calls, code-review and autonomy files, and the autonomy run-post text now point at the record's rulings and `decision rule` in place of `Decision for` notes.
  The discussion and final-summary specs describe the new section and the appended landing section.

## Design decisions

- **The decision record, not a file beside it.**
  Every agent and reviewer of a run already reads the record, so a section inside it reaches them with no new prompt plumbing.
  It follows the carry-over blocks' model: Go-written, marker-delimited, stripped from the record's identity.
- **Pre-record parent decisions keep their notes.**
  Before a run has a decision record (pre-loom rows, a halt before Discussion-Write) the orch still files a `Decision for <slug>:` note, which the Discussion reads.
  Those are no closed-scope calls and have no run record to land in, so that route and `orchengine.DecisionNoteTitle` stay.
- **A follow-up's type label is Go's.**
  The arbiter names module labels only; Go adds `enhancement`, since a follow-up names work rather than a defect, and a note takes exactly one type label.
- **The landing section is appended by Go.**
  Rulings can arrive after the change description is written, so the section is rendered at landing from the record rather than asked of the description's writer.
- **Notes that carry work keep their route.**
  The note of BLOCKING findings an accepted over-budget round leaves is not a ruling, so it keeps its title, label and project.
  Webster's note for a Create target dropped after the scope closed is likewise work for a new task and keeps its route.

## Merge danger

**Door:** one-way
**Blast radius:** loom

A run's decision record written by this binary may carry a `## Rulings` section that an older binary validates as an extra H2 but does not strip from the record's identity.
The arbiter verdict's `follow_up` key changes shape, so a verdict written against the old prompt with a string `follow_up` no longer reads.
