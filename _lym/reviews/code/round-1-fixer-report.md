---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "root.Stat before the open instead of root.Lstat, so a link to a regular file inside the root is still read while a link to a FIFO is refused; a records root or anchor step that is no directory is refused too, since opening a FIFO there hangs the same way"
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "beyond the proposal, a lone - is taken as the undeclared flag's value (--body-file - would otherwise still read as a positional), and Judge checks the flags before the slug and payload (a flag that took the word the payload needs would otherwise refuse as a missing payload)"
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed-differently
    reason: "the Result and cappedBuffer docs say the output cap with no 8 MiB figure, which would go stale when the constant changes"
---

# Fixer report, code review round 1

## What changed

- F1: `drift defer`'s caller check admits a session `sandboxhub.RunMayWrite` permits, records it as the run's parent and refuses an unreadable permit naming the cause.
  `drift amend` is unchanged.
  `internal/driftcli` imports `internal/sandboxhub` with no cycle (the gate compiles it).
  The `defer` help, the driftcli package doc, the sandboxhub package doc, the `sandbox_hubs` template comment, `docs/overview.md` and `summary.md` state the admission.
  Red-checked in `TestCheckParentCaller`: `ASandboxOwnersRunSessionPasses` fails without the permit's pass, and `AnUnreadableSandboxPermitRefusesNamingTheCause` fails without its refusal.
- F2: the `Long` help renders the sandbox list key through `creelconfig.KeyName` and names no codex key.
- F3: `printRecord` refuses a non-regular file before the open, and `openRecordsRoots` refuses a step that is no directory.
  No test added (not a coverage gap), so neither refusal is red-checked.
- F4: `readFacts` sets `HubPathErr` when the recorded path's Bolt shortname differs from the target.
  `TestJudge/TargetNotRecordedAtItsPath` fails with `Judge`'s hub-path refusal disabled.
  `readFacts` itself has no test.
- F5: the three board read rows admit no flags.
  The repeated-flag assertions moved to `TestJudge/CategoryNoneKeyOnTentedSandbox` and `TestReadCommandLine/ValueAfterEqualsAndAsNextWord`, both on `config --set`.
  Red-checked: the first fails when only the first flag reaches the argv, the second when a flag's next word is dropped.
- F6: `readCommandLine` gives an undeclared flag its next word.
  Red-checked: `UndeclaredFlagReachesTheJudge` fails without that branch, and `TestJudge/FileFlagInPlaceOfThePayload` fails with the old check order.
- F7: a help or `--json` word asks for help only before a row is named.
  Red-checked: `HelpWordAfterAOneWordRowReachesTheJudge` and `HelpWordAfterTheRowReachesTheJudge` fail without the bound.
- F8: the blast radius reads `loom`; `lym loom validate-description` passes.
- F9: the static-prose assertions are gone and the test is `TestHelpListsEveryRow`, with a `Loosened-Check` trailer.
  Red-checked: it fails when the read rows stop rendering.
- F10: `lymdirs.LogsDirName`, `LoomDirName` and `ShedDirName` are declared once, and the records reader, loomengine, shedrun, logger and standalonegeom use them.
  The "sole declarer" statements about `shed` now say shedrun builds the run paths under it, in the package docs, `docs/overview.md` and `pattern/PATTERN-shed-driver.md`.
- F11: the three doc comments describe themselves without `keptEnvNames` or `OutputCap`.

## Self-check

- fix-code-consistency, LOW, "sole declarer" left in `docs/overview.md` and `PATTERN-shed-driver.md`: fixed.
- fix-code-consistency, LOW, lists of permitted sandbox writes omit the drift deferral: fixed.
- fix-code-correctness, LOW, a FIFO in place of a records root still hangs: fixed.
- fix-proposal, LOW, "8 MiB" pinned in two doc comments: fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
