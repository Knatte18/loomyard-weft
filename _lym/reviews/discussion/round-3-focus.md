---
round: 3
focus:
  - "In _lym/discussion/decision-record.md, D4 adds a banned token for the new origin archive-tag delete. TestNoDestructiveBypass_FabricengineProductionSource in cmd/lym/destructiveguard_test.go returns early for files on destructiveGuardAllowlist (around lines 217-219) before it checks banned tokens, and that list holds whole-file rows (around lines 87-118) for files such as destroy.go and boltsquash.go. Which internal/fabricengine files can call the new delete under the design as written, and do D4's Rationale bound, its guard acceptance criterion and the PATTERN-fabric-boundary Review bullet each state exactly that set?"
---
The entry targets the one open question of this round, on the guard that bounds an irreversible origin delete.
