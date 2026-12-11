```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each signature, output, message and behaviour the diff changes, I traced what reads or asserts it.

**Per change, the set found**

1. **`QueryScript`, `ApplyScript` and `ArmScript` take a new `to ReportTarget` argument.** Covered.
   - Callers: `runner.go:180`, `runner.go:197` and `runner.go:219`.
   - Tests: `contract_test.go:117`, `:163` and `:265`; `scripts_test.go:18` and `:51`.
   - No caller outside the package; the grep found none.
2. **The script input JSON gains a `report` key, read by `query.js`, `apply.js` and `arm.js`.** Covered.
   - All three scripts read `input.report.destination`, `.path`, `.interface` and `.method`.
   - Those names match the json tags in `busreport.go`.
   - `fillScript` (`scripts.go:65-71`) marshals the bus name as JSON, so it is escaped.
   - Two places assert the key:
     - the `TestApplyScript` and `TestArmScript` want-maps, the Arm one checking that every field of an empty target is present;
     - the runner_test `ReportOnTheSessionBus…` case.
   - The query script's input has no test of its own in `scripts_test.go`; the runner_test case covers it through `scriptInput`.
3. **The `Runner.exec` seam now returns stdout, stderr and an error.** Covered.
   - Writers: `execLogged`, `recordedExec.run` and the `busOnly` override in `contract_test.go:99`.
   - Readers: `callCapturing` and `call`.
   - `kdekit` (`internal/testkit/kdekit/kdekit.go:77-90`) builds only `kwinplace.Session` and never touches the seam.
4. **New `Runner.openReports` field.** Covered.
   - `NewRunner` sets it, and so does `newTestRunner`, which would otherwise leave a nil func that panics.
   - The `busOnly` copy in the contract test inherits the production `openSessionBusReports`.
5. **New `ErrJournalUnreadable` error, and the reworded `ErrScriptTimeout` doc.** Covered.
   - No code outside the package matches either error.
   - Runner_test asserts both.
6. **The back channel's behaviour and the package doc.** Covered.
   - Updated: `doc.go`, the `report.go` and `runner.go` file headers, the three `.js` headers, and the `readReport` and `runLocked` docs.
   - `docs/overview.md:376` describes kwinplace without naming the channel, so it stays true.
   - `docs/research/area-outside-needs-survey.md:273` says placement runs journalctl. That is still true, and the file is a measurement report, which the rubric exempts.
7. **journalctl stays in the pre-launch checks** (`prelaunch.go:64`). Consistent with the journal staying as fallback.
8. **`go.mod` / `go.sum` gain godbus.** No test in the repository keeps a list of allowed dependencies; the grep found none.
   - Farm runs and the memory cap drop `DBUS_SESSION_BUS_ADDRESS` and `XDG_RUNTIME_DIR` (`farmserve/runner.go:45`, `gatecli/farmattempt.go:41`, `proc/memorycap_linux.go:60`).
   - Under those, `openSessionBusReports` fails and the run falls back to the journal. That is what the decision asks for, and qdbus6 needs the same bus anyway.
9. **Declared PATTERN changes.** This round's directive declares none, so there is nothing to land.
10. **Commit messages.**
    - `04b79df` has a `Root-Cause:` trailer that names the defect, the journal-only read, which the diff removes.
    - Neither commit has a `Pattern-Departure:` or `Loosened-Check:` trailer.
    - The `loopwait_test` change adds a wait and loosens nothing.
11. **Repository rules on the new test stand-in (PATTERN-test-stand-ins).** Partly covered; see finding 1.

**Findings**

1. **LOW** · consistency · `internal/kwinplace/runner_test.go:661-671`, with `busreport.go:120-141` uncovered
   - The bus stand-in breaks two parts of PATTERN-test-stand-ins.
   - **Recording source.** `recordedReports` answers with the journal recording `neve-query/journal.txt`. That source names a journalctl capture; no session-bus report was ever recorded. The rule requires the stand-in's answers to be "recorded from the real thing" and the recording to name its source.
   - **Tier0 coverage.** The production code that reads the bus, `reportInbox.Report` and `reportInbox.lines` (which joins reports and runs them through `ReportLines`), runs in no tier0 test. Only the hand-run tier3 contract test reaches it. The rule requires the reading code to run over every recording at tier0.
   - Evidence: `pattern/PATTERN-test-stand-ins.md:56-62`; `runner_test.go:661-671` (the comment justifies reusing the journal recording); `busreport.go:127-141`.
   - Fix: drive `reportInbox` directly at tier0 over the recording. Either name the journal recording as the bus report's source beside it, or record a real bus report through the contract test.

No other member of the affected set is left wrong.

**Tool calls**
1. Grep for callers of the changed symbols and seam fields across the repo: the manifest held only definitions inside the package.
2. Grep for markdown docs naming kwinplace or the journal, and for any dependency allowlist test: needed to find docs and rules that describe the changed behaviour.
3. Grep of `docs/overview.md`, the area survey and areaengine for journal and dbus mentions: checks whether those docs or the area grants describe the channel.
4. Grep for code that sets or drops `DBUS_SESSION_BUS_ADDRESS`: checks which environments lose the bus that `openSessionBusReports` needs.
5. Grep of `kdekit` for the exec seam: checks whether the test kit implements the changed seam signature.

I created no throwaway repository.
