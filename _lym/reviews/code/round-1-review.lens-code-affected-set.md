```yaml
lens: code-affected-set
outcome: reported
```

I reviewed the code-affected-set lens. Each change below is listed with what it affects and whether that is covered.

- **New file `.lym/farm/lacking.json` and the `lymdirs.FarmLackingName` constant:**
  - The constant is defined once at `internal/lymdirs/dirs.go:471-474`.
  - Production uses it only through `farmLackingPath` in `internal/gatecli/farmlacking.go`; the tier0 test also uses it to name its temporary file.
  - `docs/gate-farm.md:117` names the file under the farm directory, as that doc already does for `join.log` and `start.log`.
  - `pattern/PATTERN-lym-files.md` lists no farm-directory files, so nothing there goes stale. Covered.
- **New on-disk format (the lacking-package notice):**
  - `PATTERN-sole-parsers` gains its entry at `pattern/PATTERN-sole-parsers.md:25`. It names `farmLackingWarning` as the one reader and `recordFarmLacking` as the one writer, which matches the grep: the only production write is at `pair.go:326` and the only production read is at `run.go:225`.
  - Writing and reading go through `internal/state`, and `json.Unmarshal` ignores unknown keys, so it fits `PATTERN-tolerant-records`. Covered.
- **`runFarmPair` now writes the notice:**
  - Callers are the `pair` cobra command at `pair.go:112` and the detached background pairing, `farmssh.go:749` `startDetachedFarmVerb(..., "pair")`. Both reach the write.
  - The command's long help (`pair.go:138`), `farmdoc.go:61-65` and `docs/gate-farm.md:117-120` describe the new behaviour.
  - `farmdoc.go:99` and `farmssh.go:715` still say the detached pairing's output goes to the join log, which stays true because the notice is a separate file.
  - The JSON output keys (`farm_lacks` and the rest) are unchanged. Covered.
- **New stderr warning line in `runTest`:**
  - Its condition (`MayStartListener` and a host other than local) matches the doc wording "every gate call that may send tier runs to the farm" in `docs/gate-farm.md:118` and `farmdoc.go:63`.
  - No existing test asserts `runTest`'s stderr in a way the new line would break; it is printed only when a notice file exists.
  - It is asserted in `TestFarmLackingWarning` and `TestFarmPair`. Covered.
- **`originSlug` and `holdsParentLock` moved from `run.go` to `runparentlock.go`:**
  - Same package, same bodies, and the only caller is still `run.go:205-206`.
  - The `fabricengine`, `fabriclayout` and `parentlock` imports moved with them; `PATTERN-fabric-boundary` is unaffected because the code still calls `fabricengine.ReadOrigin` in process.
  - `run.go` is now 970 lines, under the `PATTERN-file-length` cap of 1000, and it shrank. Covered.
- **Declared PATTERN changes:** the directive declares none, so there is nothing to check.
- **Commit messages and departures:** neither commit in the range has a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. No existing assertion is loosened: `TestFarmPair` only gains assertions. Nothing to judge.
- **Stencil wording:** the diff changes no stencil.

Findings: none.

Tool calls:
1. I grepped for `join.log`, `FarmJoinLogName` and `FarmStartLockName` across Go, Markdown and YAML, plus the farm lines of `PATTERN-lym-files.md`. My context lacked the docs and rules that list farm-directory files, and the background pairing's spawned verb.
2. I grepped for tests that use the farm file-name constants, for farm lines in `internal/gatecli/doc.go`, and for other docs that describe the lacking-package step. My context lacked whether anything outside the diff asserts or describes the affected names and lines.

I created no throwaway repositories.
