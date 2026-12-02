# Fix the launch-manifest-parity review findings left on main

The launch-manifest parity work left a set of review findings open in `internal/shuttleengine`, `internal/shuttleengines` and `internal/shuttleparity`.
This change fixes each, mostly by removing duplicated declarations and by pinning behaviour the parity tests did not yet cover.

## What changes

Code:

- **Manifest keys declared once.**
  The keys of the manifest items that are no skill, passage, file or shell-guard row now live in `internal/shuttleengine/manifest.go`:
  `PromptEngineKey`, `HandWrittenPromptKey`, `QuestionDenyKey`, `BatchingNudgeKey`, `DenyNoticeKey`, `CreelTrustKey`, `SubagentPassageKey` and `HeddleFileKeyPrefix`.
  `claudeengine` and `codexengine` drop their private copies and use these.
  The comparison matches items by channel and key, so one declaration keeps the two engines from drifting apart.
  Each engine keeps the keys only it records: `settingsKey` in Claude, `sandboxModeKey` and `instructionsSizeKey` in Codex.
- **One spelling of the missing-item way forward.**
  `shuttleparity.MissingItemWayForward` holds the sentence.
  The `manifest` verb in `internal/shuttlecli` appends its own clause to it, and the seat and producer parity tests print it instead of a second copy.
- **A failed read of heddle's file entries no longer drops the passages.**
  `readHeddleStanding` in `cmd/lym/passagereader.go` still returns an error when the passages cannot be read.
  When only the file entries fail, the session launches with its passages and no file entries, and a warning with a way forward is logged.
  The file entries serve only the launch manifest, so the session itself loses nothing.
  The conversion lives in `standingFromHeddle` so a test can reach it.
- `shuttleparity` names the fanned burler role prefix as `fannedBurlerPrefix`, which the new seat test also uses.
- `shuttlecli.manifestEngines` builds the verb's engine set under the manifest-only seams, so a test can build the same set.

Tests:

- **The verb's engine wiring** is exercised in `internal/shuttlecli/manifest_test.go`.
  The test binary's `lym` stand-in now covers Codex's guard hooks as well as Claude's.
- **The reference manifests are checked for content.**
  The seat parity test fails when no Claude manifest holds one of the compared channels.
  The fixture's hub now sets `gate.refuse_raw` through the gate module's writer, and the test fails when the refuse rows `shellguard` adds are absent from Claude's guards.
  It also fails when `shellguard` adds no row for the fixture's prefix, so the pin cannot pass by checking nothing.
- **The burler seats are pinned.**
  The test checks that each profile builds its assistant seat, and that every fanned seat but the assistant forks its lenses.
- **A failed start keeps no manifest copy.**
  `internal/shuttleengine/run_test.go` fails the strand registration after the launch wrote a manifest and asserts that no manifests directory remains.
- **Claude's instruction-source keys are checked from a sub folder.**
  With the anchor in a sub folder holding its own `CLAUDE.md`, the keys stay relative to the repository root.
- The parity fixture's Claude config directory moves to `.claude` under the fixture's home, where a default-account launch reads it.
- `passagereader_test.go` covers the file-entries failure path.

## Design decisions

- The shared keys sit in `shuttleengine` beside `WebsterForkDenyKey`, which already lived there for the same reason.
  Engine-only keys stay in their engine.
- The file-entries failure is logged and tolerated rather than returned, because the failure costs the manifest an item and the session nothing.
  The passages failure stays fatal, since the passages reach the session.

## To check by hand

Nothing is left unrun by hand.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
