# The autonomy module carries triage, intake and tidy removals through lym verbs

`autonomy-board-module` · Task · enhancement, dobby, board, orch, stencil, heddle, pattern, docs · starting · Worktree-Create

Decision record: [Sketch](decision-autonomy-board-module.md)

Depends on: [`run-relay-split`](design-run-relay-split.md)

Filed from the Sketch `autonomy-full-module`.

Takes: run-relay-split's module frame, which runs only at full and carries the release offers, the run relay that takes every line the module does not, and board-triage-start-verb's lym board triage start and its record. Code facts: the triage and sweep lines are in internal/dobbyengine/triage.go, the intake step and its memory in intake.go, and the tidy conclusion in tidy.go (settleTidy, tidyRemovesNotes); the intake verb is internal/boardcli/intakestart.go; the board has no admission by program name but the one run-relay-split adds for the relay.
Delivers: D6's rest: stopclass.Decide per item and its three verdicts, stopclass.OperatorReach, the instructions that put an item to the operator by user note and keyless knock-off, dropped and failed verbs, and the board's admission of the module's name for its own steps only. D7's rest: the in-process hand-over of triage and sweep lines, a triage agent's conclusion, a tidy report and an intake conclusion, with its outcomes and the triage memory; the split of a line by each note's verdict; the Decision title check; sweep lines only while the module runs; and the intake timer in place of the dobby's timed step. D8's rest: the module runs lym board triage start in place of the dobby's own step and takes the hand-on while it runs, the intake verb's left-out issues and the issue memory moved to the module's cache, and the tidy report's removal list with the re-check before each removal. D11's Knock-offs rule in orch-role.md. D12 whole, with the lines earlier parts already corrected checked against it. The docs on the split's work as a whole: the autonomy prose of docs/overview.md.
Exports: The module's hand-over of a line and its outcome, called by the dobby's tick through internal/beamcli in this part; stopclass.OperatorReach, called by internal/autonomyengine and by the run relay's operator instruction in this part; the leave-out list of lym board intake start, passed by internal/autonomyengine in this part.

The part changes these packages:

- internal/autonomyengine (about 800 changed lines)
- internal/dobbyengine (about 560 changed lines)
- internal/beamcli (about 140 changed lines)
- internal/boardcli (about 150 changed lines)
- internal/boardengine (about 80 changed lines)
- contracts/orchrole (about 30 changed lines)
- contracts/stencils (about 30 changed lines)
- internal/heddleengine (about 15 changed lines)
- pattern (about 10 changed lines)
- docs (about 40 changed lines)
