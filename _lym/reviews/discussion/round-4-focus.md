---
round: 4
focus:
  - "decision-record.md D4, its reminder sentence and its Rationale: does the record state exactly which open items the dobby reminds of? The candidates are a knock-off it posted itself, either a halt stamped `settle: operator` (internal/dobbyengine/knockoff.go:400-404) or a stall it posted (knockoff.go:670), suppressed while a pause record covers the run (holdKnockOffs, knockoff.go:445-463), and a wait at a row listed in internal/beamcli/dobbydeps.go:904 (PR-Review, Sampler-Session). Does it also state that the `[operator] held <slug>:` line (internal/autonomyengine/held.go:180, and the orch's), `[operator] split ready` (contracts/orchrole/role-raddle-split.md:9), `[operator] merge ready` (contracts/orchrole/role-beams.md:77) and a knock-off the orch relays get no reminder?"
  - "decision-record.md D6, the `scanThreads` bullet: past `threadRetention` (24 hours), does the record give the answer path for each kind of knock-off? Under the latest reminder line or top-level naming the slug for items the dobby reminds of; top-level naming the slug only for every other kind, with a thread reply under such an item not read. Does the D6 acceptance criterion cover the top-level-only case?"
  - "D4/D6: does the record settle, with evidence, whether a halt the orch relays as a knock-off without a `settle: operator` stamp later becomes a stall the dobby posts and reminds of at `full`? The stall post path is internal/dobbyengine/knockoff.go:640-675, gated on `lymActs(stopclass.ActionKnockOff, level)` and `slowKind`. Or does it leave this as a deferred research question?"
---

Round 4 checks only the reminder-scope fix to D4/D6 that round 3 asked for. The other keys from earlier rounds are resolved.
