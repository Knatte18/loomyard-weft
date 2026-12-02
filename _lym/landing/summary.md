# Close the launch-manifest-parity review findings left on main

The quality review in `docs/research/weaver-bench-quality-review/review.md` reported findings against the launch-manifest-parity change.
This change fixes those that still hold on main.

## What changes

- **Shared manifest keys (F1).** `internal/shuttleengine/manifest.go` declares the compared item keys once, beside `WebsterForkDenyKey`:
  `PromptEngineKey`, `HandWrittenPromptKey`, `QuestionDenyKey`, `BatchingNudgeKey`, `DenyNoticeKey`, `CreelTrustKey`, `SubagentPassageKey` and `HeddleFileKeyPrefix`.
  `claudeengine` and `codexengine` drop their private copies and key their items with these.
  The comparison matches items by channel and key, so a key edited in one engine alone used to make an item read as missing.
  Each engine keeps the keys of the settings items only it records.
- **One missing-item way forward (F4).** `shuttleparity.MissingItemWayForward` holds the sentence that names `internal/shuttleengine/codexengine`.
  The `lym shuttle manifest` refusal builds on it and keeps its "run no Codex bench" tail.
  The seat and producer parity tests print the same constant.
- **A failed file-entry read keeps the passages (F9).** `readHeddleStanding` in `cmd/lym` used to return an empty `Standing` when the second heddle read, `FileEntries`, failed.
  The session then launched with none of its standing passages.
  Now the failure is logged with `lym heddle list` as the way to inspect the store, and the session gets its passages with no file entries.
  The file entries serve only the launch manifest.
- **The verb's engine wiring is tested (F7).** `shuttlecli` builds the verb's engine set in `manifestEngines`, under the hook and sandbox seams that run nothing.
  A new test prepares a Codex launch through it on a machine with a plugin session-start hook and `codex.sandbox_mode: auto`.
  The manifest must list the hook as omitted with `shuttleengine.ErrHookUnrun`'s text, and the sandbox as `workspace-write`.
  Building the set with `shuttleengines.New` would run the hook and the probe and fail that test.
  The package's `TestMain` now points Codex's lym binary at the stand-in path too.
- **Parity test coverage (F5 in part, F13, F14).** The parity fixture's hub now has a gate config whose `refuse_raw` lists one prefix, so the refuse-raw guard row reaches both manifests.
  `TestSeats_CodexManifestHoldsClaudes` now also fails in these cases:
  - no seat's Claude manifest holds one of the compared channels, or the refuse-raw row;
  - the burler builder stops building the assistant seat of the solo or the fanned profile;
  - a fanned burler seat other than the assistant stops setting `ForkSubagents`.
  Without these checks, comparing against an empty reference manifest reported nothing.
- **Engine test rows (F8 in part, F15).** `TestPrepare_WritesTheManifest` in `claudeengine` gains a row with the anchor in a sub-folder of the repository.
  It expects the root-relative keys `CLAUDE.md` and `sub/CLAUDE.md`.
  `TestRunner_Start_KeepsTheManifestCopy` gains a row whose strand registration fails.
  `Start` must return an error and leave no `manifests` directory.

## Design decisions

- Several findings had already been fixed on main, so this change leaves them alone.
  They are F2, F3, F6, F10, F11 and F12, and the parts of F5 and F8 the review flagged as only partly open:
  the fixture's repository `CLAUDE.md` and the no-repository row already exist.
- For F9, the error handling moved into a pure function, `standingFromHeddle`.
  Its test passes a read error directly.
  Both heddle reads take the same lock and read the same file, so a real store cannot make the second read fail while the first succeeds.
- `fannedBurlerPrefix` names the fanned burler profile's role prefix in `shuttleparity`.
  Both the builder and the new seat-name checks use it.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
