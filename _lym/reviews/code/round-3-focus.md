---
round: 3
focus:
  - "Landing narrowing, in internal/gatecli/scope.go (narrowDiffOnlyTiers, tier0BaseScope and the path rules they pass on). The arbiter ruled that on a gate key of scope all, gate.tiers.<tier>.diff_only, gate.risk.low_paths and --tier0-base narrow only tiers of the row gate.scoper names, every tier of another row runs whole, and a changed source file of another hub language that the row cannot place makes the narrowed tiers run whole, while a file the row can place still narrows. Inert files and input_paths keep their handling. Does the committed code do this for all three triggers, including a hub whose gate.scoper names a row other than tier0's, and does any guard invocation that follows a narrowed tier0 still match it?"
  - "Forms outside landing: the computed, --base and --card forms share the derivation code with the landing narrowing (the diffShare field in internal/gatecli/scopekind.go and dotnetDiffShare, importDiffShare and rustDiffShare). Does any change made for landing alter what those three forms run?"
  - "Coverage of the landing behaviour in internal/gatecli/scopes_integration_test.go: is there a case on a landing key in a hub of two languages that would fail if a tier of another row narrowed, or if an unplaced source file of another language were passed over?"
  - "Text about landing narrowing: the comments of the changed functions, the --tier0-base text in internal/gatecli/doc.go, docs/languages.md, docs/rust-hub.md, and the diff_only and low_paths comments in internal/gateslot/template.yaml. Does each say what the code does?"
---
The one open matter is the landing narrowing, so the focus stays on it and on the derivation code it shares with the other forms.
