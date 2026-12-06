---
round: 3
focus:
  - "Check whether a test fails if `wire` in internal/loomcli/wiring.go stops copying gate.yaml's language name into `Env.HubLanguage`: the tests that set `c.env.HubLanguage` by hand in internal/loomcli/validateparts_test.go (`TestValidatePartsCmd`) do not drive `wire`, so look for a wire-driven loomcli test over a hub whose gate.yaml names a non-go scoper that asserts the resulting `c.env.HubLanguage`."
  - "Check whether a test fails if `NewPartsGate` in internal/loomshed/partcheck.go, or the parts gate closure built from `env.HubLanguage` in internal/shedrecipe/entries_gate.go, stops passing the hub language on: every `NewPartsGate` call in internal/loomshed/partcheck_test.go passed an empty language at the round 2 review, so look for a case with a non-go language that accepts a Go file unit."
---

Round 2's one finding concerns test coverage of the hub language path.
The remaining ratchet, spec and duplicate-row findings were resolved.
