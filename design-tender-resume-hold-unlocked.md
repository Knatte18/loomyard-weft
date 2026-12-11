# Tender resume reads the adopt hold outside the pause record lock

`tender-resume-hold-unlocked` · Task · bug, tender · starting · Worktree-Create

`Resume` in `internal/tenderengine/resume.go` reads the board's adopt hold with `readBoltHold` at line 140, outside the pause record's lock,
and then acts on that snapshot inside the locked `liftEntries` update (lines 159-181): `hold.Standing` decides which bolt-hold entries are kept and which replacement entries are written.

A hub-wide `lym tender resume` that reads the hold as not standing, followed by an adopt whose hold the dobby writes into the pause record before the resume's update runs,
lifts those fresh bolt-hold entries and writes no replacements.
Their sessions get resume lines and their pair pushes spawn while the adopt hold stands, until the dobby rewrites the hold at its next tick.
The refusal of a slug resume at lines 144-152 has the same read-then-act shape.

Fix in one line: read the adopt hold inside the pause record's update.
