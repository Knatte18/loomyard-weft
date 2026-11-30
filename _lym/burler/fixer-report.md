---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
---

# Fixer report

All findings fixed.
The last tier0 run over every touched package passed (3276 passed, 0 failed, 48 skipped).

## Changes

- F1, F11: the shared item keys and `DirectoriesDownTo` moved to `internal/shuttleengine/manifest.go`; both engines use them.
- F2: `InstructionFiles` returns the named constants.
- F3: `claudeEngineName` and `codexEngineName` in `internal/heddleengine/target.go`.
- F4: `shuttleparity.MissingItemWayForward`, used by the verb and both parity tests.
- F5: the parity fixture anchors in `sub`, with a root `AGENTS.md` and `CLAUDE.md`, the folder's own `CLAUDE.md`, and a hub `gate.yaml` with `refuse_raw: [go test]`.
  Every builder still builds, and a sparse `gate.yaml` loads.
- F6: the passage reader is `readStandingPassages` in `cmd/lym/main.go`, tested in `cmd/lym/passagereader_test.go`.
  The test passes in tier0; `lock.TrackedLockPath` only joins a path.
- F7: `reportEngines` in `internal/shuttlecli/manifest.go`, with `TestReportEngines_RunNoHookAndNoProbe`.
- F8: rows `SubFolderAnchor` and `NoRepository`; the anchor moves by setting `engine.dirs.Anchor`.
- F9: unreadable file entries are logged and left out, and the passages are returned.
- F10: the verb's bounds are listed in `pattern/PATTERN-engine-parity.md`.
- F12: row `UnwritableManifest` in each engine; a directory at `manifest.json` makes the write fail.
- F13, F14: channel and burler seat assertions in `TestSeats_CodexManifestHoldsClaudes`.
- F15: row "a failed start keeps no copy", using `fakeReed.AddStrandErr`.

### Red checks

Each was run with the covered code broken, failed as listed, and the code was then restored.

- `TestSeats_CodexManifestHoldsClaudes`:
  - Codex fallback filename, pointers and refuse list dropped: Codex lacks `CLAUDE.md`, `sub/CLAUDE.md` and guard `refuse-raw` (F5).
  - Claude skill listing dropped: no `skill-listing` item (F13).
  - Assistant and fans removed from `buildBurlerTables`: assist seats not built, fanned seats not forking (F14).
- `TestReportEngines_RunNoHookAndNoProbe`, engines built with `shuttleengines.New`: the hook ran, so the omitted reason was `exit status 127` (F7).
- `TestReadStandingPassages_SplitsPromptAndFileEntries`, file entries emptied in the conversion: `FileEntries = []` (F6).
- `TestPrepare_WritesTheManifest` (claudeengine):
  - `SubFolderAnchor`, keys made relative to the working directory: no `sub/CLAUDE.md` (F8).
  - `NoRepository`, `hasRoot` guard bypassed: the global file was listed (F8).
  - `UnwritableManifest`, write error swallowed: `Prepare` returned nil (F12).
- `TestPrepare_WritesTheManifest/UnwritableManifest` (codexengine), write error swallowed: `Prepare` returned nil (F12).
- `TestRunner_Start_KeepsTheManifestCopy`, copy made before strand registration: the `manifests` directory existed (F15).

F4 changes only the constant's name and home in the parity tests, so it was not red-checked.

## Disputed

(none)

## Deferred

(none)

## Rulings

(none)
