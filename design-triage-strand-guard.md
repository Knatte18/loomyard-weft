# The board guard of the triage strand, its record reader and the triage role name

`triage-strand-guard` · Task · feature, board, cwd, reed · running · Code-Burler-Review

Decision record: [Sketch](decision-triage-strand-guard.md)

Filed from the Sketch `full-triage-agent`.

Takes: D5 whole, bar its clause that the dobby writes the triage record at the start and removes it at the conclusion, which the second part builds; and D2's clause that seats the role `triage` in `agentname`, the constant only, since `agentconfig` is the second part's. The guard follows the intake guard's shape: `checkIntakeStrand` in `internal/boardengine/intakeguard.go`, judged in the `Board` write path after `applyDraftRule` and `stampReleases`, with the listing handed in through `boardengine.Config` as `IntakeListing` is, and `internal/boardcli/cli.go` matching the strand's role and loading the record as it does for intake. `checkDiscussedPromotion` still applies to the triage strand. `store.go` is past the file-length cap and may only shrink, so the guard goes in its own file.
Delivers: A board opened by a session of the `triage` role reads the triage record and lets that strand make only D5's create write and skip write, each judged on the net change under the write lock; every other change, and every write by a strand the record does not name, is refused with a way forward naming the two writes; `checkTaskCreation` passes the strand the record names and still refuses every run agent.
Exports: `agentname.RoleTriage` (`triage`); `lymdirs.TriageRecordName` and `hubgeom.TriageRecordPath`, the record's file in the dobby's geometry under `.lym`; `boardengine.TriageRecord`, JSON keys `strand` (the agent's full strand name) and `listing` (its listing's slugs), with `boardengine.ReadTriageRecord(path)`, which the second part's writer marshals the same type for.

The part changes these packages:

- internal/boardengine (about 600 changed lines)
- internal/boardcli (about 90 changed lines)
- internal/agentname (about 6 changed lines)
- internal/hubgeom (about 12 changed lines)
- internal/lymdirs (about 4 changed lines)
