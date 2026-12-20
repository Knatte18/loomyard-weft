---
round: 1
focus:
  - "Hub identity on both sides (internal/tenting/startlabel.go StartLabel, internal/dobbyengine/tenterbudget.go foreign): is the label's hub, taken from boltDir's parent directory, derived the same way as the dobby's own hub name in every hub layout (suffix, symlinked path, control characters, cut)? A mismatch would pass over a hub's own alerts. Can any two hubs yield the same name?"
  - "Coverage of tented starts: trace every construction of a tenting.Confinement and every tented launch, revival, code run, gate or test run, host git child and check start. Does each one the goal names carry a label, and is any left to the unlabelled every-hub fallback?"
  - "Pane label (Confinement.PaneStrand, labelWords): is agentname.StrandNameEnv exported in every shell that runs a launch or revival line, including nested and stored-line cases? What label and alert text result when it is unset or empty?"
  - "Label limits: the pane-line path skips the control-character strip and the 256-byte cut that StartLabel applies. Can a hub plus strand name make tenter refuse the start?"
  - "Stored pane lines: does Unwrap and cutLabel read back every shape labelWords writes, including hub names with quotes or spaces, and every shell dialect Line can be given? Are there other readers of the line's shape that the new flag breaks?"
  - "Pin bump: does any live place, document or embedded policy or fixture still state v0.16.0 or depend on behaviour v0.17.0 changed (docs/tenter-network.md included), as opposed to a historical record?"
  - "Changed pane lines and tests: do tests outside the diff, including other build tiers, assert the old `tenter run` line shape? Do the new tests cover the code-run label, the foreign-label pass-over and the cursor past it?"
  - "Prose against code: do docs/tenter-network.md, the internal/dobbyengine/doc.go bullets and the new comments match what each start kind actually labels and what each alert actually prints, and do they follow the repository's comment conventions?"
---

Seed for round 1, from the committed diff and the record's goal.
The record's sections below the goal are empty, so the goal's three steps are the answer key.
