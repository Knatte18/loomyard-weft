```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to a Goal point of the decision record, and each Goal point to the changes that build it.

**Decisions.** The record has no `Added after Discussion` entries. The Goal's Work list gives these points:
- G1: add a counted process start to `internal/testkit` and switch the `exec.Command` tests to it.
- G2: add a counted wait helper for polls and move the existing polls onto it.
- G3: update the package doc that states the gap.
- G4: raise the package baselines through the ratchet's stated step.
- G5 (a limit, not work): a process production code starts stays out of the kit's reach.

**Changes and what they trace to**
- C1, new kit `internal/testkit/execkit` (`execkit.go`, `execkit_test.go`, `testmain_test.go`): G1.
- C2, `exec.Command`/`CommandContext` swapped for `execkit` in test files under `cmd/lym`, `internal/*` and `tools/*` (diff pieces 002–039, 041 testmain, 042, 045, 047–053, 055, 056): G1.
- C3, new kit `internal/testkit/pollkit` (`pollkit.go`, `pollkit_test.go`, `testmain_test.go`): G2.
- C4, ticker and timer polls moved onto `pollkit.Until`: G2. The sites are lymbin `cancelOnceFileExists`, farmlive `waitUntil`, machinecli `awaitSettledEntry` and `awaitNoProcessIn`, reedcli `eventually`, shuttlecli `finishDone`, claudeengine `requireProcessGone`, slackengine `eventually`, termwindow, and viewcli `startBuiltServer`, `pollUntil` and the serve-state wait.
- C5, bare `<-time.After(d)` pauses turned into `time.Sleep(d)` in `dobbyengine/loop_test.go:447,738` and `viewcli/header_linux_integration_test.go:209`: these are not polls, so they trace to the Goal's gap statement ("a timer wait … a channel receive goes uncounted") rather than to a Work bullet. Same purpose as G2, so I count it as traced.
- C6, `dobbyengine/loop_test.go` hold cut from `lock.ProbeGrace+time.Second` to a 600 ms `loopLockHoldTime`, with the helper renamed (commits 5820909, 04c7947): forced by C5. A `time.Sleep` of a second or more in a tier0 file gets flagged (`pattern/PATTERN-test-speed.md:142`). Whether the new value is correct is not this lens's question.
- C7, `costkit` package doc: G3. The `testcost.Counts.Processes` doc and `internal/testkit/doc.go` are forced by C1 and C3, since both docs had gone stale.
- C8, scan and allowlist updates: forced by C1 and C2. These are `testcover/spawnscan.go` `runsGoCommand` with its fixture rows, the `tierpurity` banned tokens, the trimmed `hermeticenv` allowlist, the `spawnobservability` allowlist entry, and `testkit/enforcement_test.go` `kitMayImport` with its row.
- C9, the new bullet in `pattern/PATTERN-test-speed.md` (lines 342–345): forced. The background's cost-line description is a rule document C1 and C3 made stale.
- C10, the `PATTERN.md` entry for `PATTERN-test-speed` gains "non-git processes via `execkit`, polls via `pollkit`" and rewords "which tests to write per the shipped test-economy rules" to "tests per the test-economy rules" (commits 0cc3a13, dfefdd2, 5820909): only partly traced, see F1.
- C11, baseline raises: G4. They live in the hub's `package-baselines.json`, not the diff. That file holds 50 raises under slug `gate-package-rat-followup-6a6f0c`, one per converted package, with a stated reason.

**Decisions and the changes that build them**
- G1: C1 and C2, with C8 forced. Built except `internal/proc`'s in-package tests, see F2.
- G2: C3 and C4, with C5 and C6 forced or adjacent. Built. The polls left alone fit the exceptions the change description lists: quiet windows, deadline timers in a `select` that fire only on failure, tickers inside fakes (`gitexec/export_test.go:94,141`), an open-ended prober (`beamcli/dobbyreexec_unix_integration_test.go:111`), and loops already on `time.Sleep`.
- G3: C7. Built.
- G4: C11. Built through `lym gate baseline raise`.
- G5: held. The only non-test files the range changes are docs, the two kits, `spawnscan.go` and `testcost.go`, and no production code was changed to start processes through a kit.

**Findings**

F1. LOW, scope. Location: `PATTERN.md:77`.
The entry for `PATTERN-test-speed` adds a new binding rule ("non-git processes via `execkit`, polls via `pollkit`") that the Goal does not ask for. To fit the entry's length cap it also drops "which tests to write" and "shipped" from an unrelated clause. Updating the background bullet (C9) is forced because that text went stale. The entry's new rule and the rewording of an untouched clause are not forced, and no `Pattern-Departure:` trailer or declared change covers them.
Fix: restore the original clause wording ("which tests to write per the shipped test-economy rules"). Keep the new kit clause only if the parent agrees to the added rule; otherwise leave the entry unchanged and let the background bullet carry the convention.
Evidence: base `PATTERN.md:77` from `git show 46dab74f:PATTERN.md`, the current entry in diff piece 001, and the commit log of the range.

F2. LOW, scope. Location: the `internal/proc` in-package tests: `proc_linux_test.go:60,96,300,313-314,347,359`, `tied_linux_test.go:61,107`, `envmarker_linux_test.go:19,21`, `procgroup_linux_test.go:52,54`, `killpid_test.go`, `isalive_test.go`, `tied_test.go:20` and `proc_windows_test.go`.
G1 names `internal/proc` as one of the three main packages to switch, but these in-package tests still use raw `exec.Command` and stay uncounted. The import cycle (execkit → costkit → proc) is real and the change description states it. The costkit doc's "one a test starts around that kit, goes uncounted" covers the gap, but neither the doc nor the pattern names `internal/proc` as a standing exception.
Fix: leave the code as it is, and name the `internal/proc` exception and its cause in the costkit package doc's uncounted list, so the remaining gap is stated where the Goal wanted the gap stated.
Evidence: my handler-context grep of the remaining raw `exec.Command` calls, `_lym/landing/summary.md` ("The in-package tests of `internal/proc` keep `os/exec`"), and diff piece 042.

No other change lacks a trace. No tool calls made; no throwaway repositories created.
