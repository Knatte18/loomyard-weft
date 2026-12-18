# lym board triage start and lym board release-offers, with the triage record the dobby concludes from

`board-triage-start-verb` · Task · enhancement, board, dobby, batten, pattern, docs · starting · Worktree-Create

Decision record: [Sketch](decision-board-triage-start-verb.md)

Depends on: [`autonomy-two-levels`](design-autonomy-two-levels.md)

Filed from the Sketch `autonomy-full-module`.

Takes: autonomy-two-levels landed: note-to-task, release-draft and the verdict module are in the table. Code facts: the start of the triage agent is in internal/dobbyengine/triageagent.go, its record and strand guard in internal/boardengine/triageguard.go, and internal/boardcli/intakestart.go with internal/intakeagent and battencli.IntakeShuttle is the shape to follow; the import allowlist of internal/dobbyengine (seam_enforcement_test.go) needs a line for internal/triageagent. The raddle store's drafts and the offer planning are in internal/autonomyengine/release.go.
Delivers: D8's triage bullet: internal/triageagent (new) holds the agent's prompt, spec and start, taken out of internal/dobbyengine; lym board triage start (new) with its payload, record, refusals and left-out notes; the dobby concludes the agent from that record, with the deadline, the owed and mailed hand-on marks, the ended mark checkTriageStrand reads, the older build's records, and no triage agent entry of its own. Until autonomy-board-module lands, the dobby's own triage step runs the verb as a child where note-to-task answers module, and the hand-on goes out by the path it takes today; the module's hand-over of a line and of a hand-on is that part's. D8's release bullet: lym board release-offers (new), and the offer compared by revised. Today's offer step in internal/autonomyengine reads the verb as a child, and converts each fingerprint its record holds to the revised values of its first read, so no standing draft is offered again. The intake and tidy bullets are autonomy-board-module's.
Exports: lym board triage start, run as a child by the triage step of internal/dobbyengine in this part; lym board release-offers, run as a child by the offer step of internal/autonomyengine in this part; internal/triageagent's start, called by internal/boardcli in this part, and its record reading, called by internal/dobbyengine in this part.

The part changes these packages:

- internal/triageagent (about 420 changed lines)
- internal/boardcli (about 570 changed lines)
- internal/boardengine (about 250 changed lines)
- internal/dobbyengine (about 400 changed lines)
- internal/battencli (about 70 changed lines)
- internal/autonomyengine (about 120 changed lines)
- internal/beamcli (about 70 changed lines)
- internal/hubgeom (about 10 changed lines)
- docs (about 20 changed lines)
- pattern (about 5 changed lines)
