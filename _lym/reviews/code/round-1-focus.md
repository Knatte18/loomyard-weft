---
round: 1
focus:
  - "internal/shuttleengine/manifest.go, claudeengine/manifest.go, codexengine/manifest.go: do the shared manifest item keys leave no second literal declaration in either engine or in tests (F1)?"
  - "internal/shuttleparity/prepare.go, seats.go and internal/shuttlecli/manifest.go: does one constant hold the way forward for a missing Codex item, and does no verb or test spell it again (F4)?"
  - "internal/shuttlecli/manifest.go, manifest_test.go, testmain_test.go: does the engine-set builder behave as before for the verb, and does the test really prove no hook or sandbox probe runs (F7)?"
  - "cmd/lym/passagereader.go: when the file-entry read fails, are the session's passages kept, and is the failure still reported rather than swallowed (F9)?"
  - "internal/shuttleparity/seats_test.go, producers_test.go: do the new pins cover the reference manifests holding items, the burler assistant and fanned seats, a refuse_raw guard row and every compared channel (F13, F14, F5), with expected values independent of the code under test?"
  - "internal/shuttleengine/run_test.go and claudeengine/manifest_test.go: is a sub-folder anchor's instruction-source keys pinned (F8), and does a failed start keep no manifest copy (F15)?"
  - "Commit 7e5387c2a (parity fixture installs Claude's setup for a default-account launch): is the change within the record's scope, and does it weaken no existing assertion?"
  - "Test economy across the diff: any new test that duplicates another, or a tautological expectation computed by the code under test."
---

Round 1 seed. The decision record holds only the board entry listing findings F1, F4, F5, F7, F8, F9, F13, F14 and F15,
so each focus entry maps one finding to its place in the diff.
