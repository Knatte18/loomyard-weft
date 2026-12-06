---
round: 2
focus:
  - "internal/gatecli/tierrun.go and internal/loomcli/wiring.go: do both files stay at or under their entries in the PATTERN-file-length ratchet in cmd/lym/filelength_test.go? Settle it by running lym gate test ./cmd/lym -- -run TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet."
  - "Hub language path: does the language named by a hub's gate.yaml reach the parts check through wiring.go, shedrecipe.Env.HubLanguage, entries_gate.go and NewPartsGate, and through the validate-parts verb in internal/loomcli/validate.go? Does a test in the diff fail if either path drops it, given a non-go scoper hub and a plan: export naming a .go file unit?"
  - "contracts/specs/loom-parts-spec.md handle-malformed row: does its text match what CheckExportName in internal/partsparser decides under the hub's language row, and under the plan format's absent language when the hub has no gate config?"
---
