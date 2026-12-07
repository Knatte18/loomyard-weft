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
---

## Changes

- **F1** (`c116fb616`): the three `farmlisten` tests build the expected protocol from `farmwire.ProtocolVersion`.
  `lym gate test ./internal/farmlisten` passes at tier0.
  The verify gate then found `relay_test.go` not gofmt-formatted, a missing space left by that edit.
  `cdf28fb48` formats it; `TestGofmt_ModuleFilesAreFormatted` and `farmlisten` pass at tier0.
- **F2** (`59ad3e74f`): `TestRunnerCopiesTheCrashReportOfACrashedDotnetRuntime` requires valid JSON between the opening and closing lines.
  Red check, which settles the fix's unverified point: with `text.Write(content)` removed from `crashReportText`,
  the test ran at tier2 and failed with `the copied report = ""; want the report's JSON`.
  With the line restored it passes.
- **F3, F6** (`9fefff3ca`): the new `writeCrashReportBody` writes the content or the reason it is left out, and opens a regular file alone.
  `crashReportText` writes the opening and closing lines around it, so every path closes.
- **F4** (`9fefff3ca`, `ad32b6118`): `maxCrashReports = 16` bounds the reports copied and named, and an output line counts the rest.
  The package docs of `farmserve`, `farmwire` and `gatecli`, the `RunResult.CrashReports` comment and the change description state the bound.
- **F5**: the change description's door is `one-way`. `lym loom validate-description` passes.

F3, F4 and F6 add no test, since none of them is a coverage-gap finding.
After the last code change, `farmserve` passed at tier0 and tier2, including the crash report test on its own.
`farmwire` and `gatecli` passed at tier0 after the comment-only change.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW, `farmwire` and `gatecli` comments do not state the 16-report bound: fixed (`ad32b6118`).
- fix-proposal, LOW, the same two `farmwire` statements: fixed, merged with the above.
- fix-affected-set, LOW, the same three comments: fixed, merged with the above.

## Disputed

## Deferred

## Rulings
