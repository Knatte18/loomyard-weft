---
dispositions:
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed-differently
    reason: "The probe envelope is read with lymbin.RunWithEnvSplit, not lymbin.Run: Run returns stdout and stderr combined, so a log line would break the envelope's decoding. The rest of the proposed change is made."
  - id: F18
    disposition: fixed
---

# Plan round 2 fixer report

## Changes

- F15, card 8: an install checks all three parts against the manifest before any step.
  The `lym` check is made on the copy that is probed and renamed, a mismatch is a plain error that records nothing,
  and step 2 mirrors the checked extraction.
  `TestInstall` gains the tampered-part and escaping-entry rows.
- F15, card 4: `ExtractPluginTar` refuses other entry types and writes only through an `os.Root`.
  Its symlink therefore goes through `os.Root.Symlink`, which the link scan does not match
  (`internal/fslink/linkcalls_enforcement_test.go`), so the sentence giving it an allowlist key is replaced,
  and the PATTERN section names the call.
- F15, card 9: the sentence on what bounds an offer names the manifest check too.
- F16, cards 6 and 8: the probe verb carries `clihelp.SkipStencilSeedAnnotation`
  (read: `cmd/lym/stencilseed.go`, the early return precedes hub resolution).
- F17, card 9: the rows that reach the probe move to the tier1 `TestAProbedReleaseIsInstalled` in its own file,
  with `internal/lymrelease#RunProbe` in Uses.
  Card 8 no longer says `RunProbe` is reached only in production.
  Card 9's tier0 estimate and the overview's budget line are corrected.
- F18, card 11: the image and command go into the test's doc comment as an indented code block, not a commit body.
- `lym loom validate-plan` reports `ok` after the last edit, with informational findings.

No test code was added or changed, so none was red-checked.

## Self-check

- fix-consistency, MEDIUM (checked `lym` copy left behind when steps 1 and 5 are skipped): fixed; card 8 removes it.
- fix-consistency, LOW (tier0 test name claims an install it no longer checks): fixed; renamed to `TestAReleaseOfferShortOfTheProbeInstallsNothing`.
- fix-claims, MEDIUM (docker command fails the comment lint's line length): fixed; card 11 splits it with `\` continuations.
- fix-claims, MEDIUM (leftover `lym` copy): fixed, merged with the fix-consistency finding.
- fix-proposal, MEDIUM (docker command line length): fixed, merged with the fix-claims finding.
- fix-proposal, LOW (leftover `lym` copy): fixed, merged with the fix-consistency finding.
- fix-affected-set: no findings.

## Disputed

## Deferred

## Rulings
