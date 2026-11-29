```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: for each behaviour the diff adds or changes, the test row that would fail if it broke.

**Per behaviour, the test that pins it**

1. A slot wait past its bound leaves caller-uncovered to the import-path scan, with no error and no wait record left behind. Pinned by `TestGlyphChain_CallerCoverage`, row "a gate slot held past the slot-wait bound…" (`internal/planglyph/glyphchain_test.go:842-846`, `:1080-1098`).
2. `NewSlottedIndex` with a pool sets a nonzero `slotWait`, so a short wait still ends in the typed load. Pinned by the `slottedEntries` subtests of `TestGlyphChain_CallerCoverageTyped` (`glyphchain_integration_test.go:555-640`): a zero bound would end the wait at once and fail the "answers as the unslotted load" comparison. The production value of one minute is not pinned, which is correct, since a test must not wait it out.
3. `NewSlottedIndex` with a nil pool runs an unslotted `go list` load. It used to return `NewIndex`. None: the only nil-pool caller is `validateprogress_test.go:52`, over a `Language: "none"` plan that runs no load.
4. The slot wait is named as a stage, with its bound. Pinned by the heldGate row's `stages` assertion (`glyphchain_test.go:1092-1094`).
5. The `go list` subprocess stage, the scan-fallback stage carrying its cause (after a slot, limits or load failure), and `referenceChecksStage`. None (see F1).
6. The index stages `formatChecksStage` and `editTestFileStage` in `ValidateFormat`. Pinned by `TestValidatePlanCmd_NamesItsStagesOnStderrPastTheQuietPeriod`, second row. The same stages in `Validate` (`--require-approved`) and in `ValidateRework`: none.
7. The loomshed stages `runRecordStage`, `doneCardStage` and `patternStage`. Pinned by the same row. `reworkHeadStage`, `seamTestStage` and `docGoStage`: none. The fixture's `Language: "none"` skips the Go-toolchain stages, and no row drives `--rework`.
8. The validate-plan stages `parsePlanStage` and `planConfigStage`. Pinned by the same row.
9. A run inside its quiet period writes nothing on stderr. Pinned by row "a run inside its quiet period writes nothing on stderr".
10. A run past its quiet period names each stage as it starts. Pinned by the second row.
11. A stage that starts inside the quiet period is named when the period runs out (the timer goroutine's `name(false)`, `validateprogress.go:138`). None (see F2).
12. A stage still running is named again every repeat interval (`validateprogress.go:139-147`). None (see F2).
13. The elapsed-time field of a stage line. Only `0s` is asserted, on a frozen clock. Folded into F2.
14. The function `start` returns stops the timer goroutine, and nothing is written after it returns. None (see F4).
15. Stdout carries only the envelope while stderr gets the stage lines. Pinned by `envelope.RequireOK(t, out.String())` with stderr on its own buffer (`validateprogress_test.go:249-256`).
16. A nil reporter writes nothing, which is the case in test binaries and in the other lightweight verbs. Every existing in-process validate-plan test that parses one merged envelope pins it: those tests run with `progress == nil`.
17. Production wiring: `wireLightweight` installs a reporter outside a test binary (`wiring.go:444-446`). None (see F3).

**Findings**

- **F1.** MEDIUM, class design. Location: `internal/planglyph/typesload.go:290,298,306,314,318`. The `go list` subprocess stage, the scan-fallback stage with its cause, and the reference-checks stage have no test, although the entry asks for the output to "say … when a check is waiting on a lock or a subprocess". Evidence: the heldGate row asserts only the slot-wait string (`glyphchain_test.go:1092`). The grep finds no test that names `scanStage`, `referenceChecksStage` or "go list subprocess". Fix: in the heldGate row, also assert the scan-fallback stage that follows the wait. In the unusable-gate row, which is tier0, capture `progress` the same way and assert the scan stage carrying its error.
- **F2.** MEDIUM, class design. Location: `internal/loomcli/validateprogress_test.go:226-239`. Nothing tests the two timer-driven behaviours: a stage named once the quiet period runs out, and the repeat interval. One row uses `quiet: 0`, so every `report` writes directly. The other uses `quiet: time.Hour` with `repeat: time.Hour`, so neither the quiet-timer write nor the ticker write is ever exercised. Removing `r.name(false)` or the ticker loop (`validateprogress.go:138-147`) leaves both rows green, and the frozen clock pins only `0s` elapsed. Fix: add a row, or a reporter-level test at the verb surface, that drives a stage blocked past a short quiet period and repeat interval. It should wait on a signal rather than a sleep, and use an advancing fake clock, then assert the expected stage line and repeat line with a nonzero elapsed time.
- **F3.** MEDIUM, class design. Location: `internal/loomcli/wiring.go:444-446`. No test checks that a real `lym loom validate-plan` gets a reporter. The `!testing.Testing()` switch excludes every in-process test, so inverting or dropping it fails nothing, and the entry's first ask (progress on stderr) is unpinned in the shipped binary. Evidence: the grep finds `stageReporter` only in `validateprogress_test.go`, which builds the reporter itself. Fix: add a tier1 `lymbin` test that runs the binary's validate-plan, or move the choice behind a field the in-process test can set, with production passing the real reporter.
- **F4.** LOW, class design. Location: `internal/loomcli/validateprogress.go:151-157`. The documented contract that nothing is written to `out` after the end function returns has no test. Evidence: no test calls `start` directly, or checks writes after the verb returns. Fix: fold an assertion into the F2 test, for example a report after the end function returns adds no line.

**Tool calls**

1. `sed` of `glyphchain_integration_test.go:520-640`: the manifest lacked `TestGlyphChain_CallerCoverageTyped`'s slotted subtests, which I needed to judge whether the production bound wiring is pinned.
2. A grep of `_test.go` files for the reporter and stage names: the manifest did not show whether any other test asserts the new stages or the reporter.
