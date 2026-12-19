```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced the code paths each decision's state meets in the code that already runs.

**Paths traced, per decision**

- **D2, ratchet entries:** `fileLengthFailures` in `cmd/lym/filelength_test.go` reads them. **Breaks** for any listed file a move takes under 1000 lines.
- **D2/D3, the completion-signal scan:** the scan reads the six listed files by function name, and a rule moved into a new file is not scanned. **Survives**, as long as each counted return stays in its audited function.
- **D3, the `allOutputFilesExist` call counts:** a pure function does no file I/O, so the count cannot move into it. **Survives.**
- **D4, folding capability fakes into `fakeEngine` "set by options":** production type assertions read the fake's method set (`crashresume.go:111`, `carryover.go:70`, `hold.go:335`, `dialog.go:52-53`, `interruptguard.go:164`, `await.go:77` and others). **Breaks.**
- **D4, the inventory rows that name the folded types:** `shuttle-reed.md:73-74` names `skillReed`, `relaunchReed`, `switchFakeEngine`, `dispatchEngine` and others. D8's row update reaches them and the verdict column stays. **Survives.**
- **D6, the enforcement tests:** they scan production files, and none names a test file or fake type (`seam_enforcement_test.go`, `promptengine_enforcement_test.go` and `modelchoicemapping_enforcement_test.go` cite only themselves). **Survives.**
- **D6/D8, readers of shuttle test files outside the four packages:** no Go, yaml or json file outside `internal/shuttleengine/` names a shuttle test file or test function. **Survives.**
- **D7 "before" figures, read from `lym gate report --slug` `package_costs`:** the reader returns hub baselines per tier, which only a landing sets. **Breaks.**
- **D7 "before" call on unchanged packages, through `lym gate test`'s carry path:** a green run already covers the unchanged tree. **Breaks.**
- **D5, the `claudeengine` tier1 hook table, counted by `execkit`:** the `sh -c` the test starts is counted. **Survives**, and the "not above" criterion is only checkable once D7 is fixed.

**Findings**

1. **BLOCKING, design, D7 (and the D5 process-count criterion): the cost reader D7 names does not report what the run measured.**
   - In `lym gate report --slug test-cut-shuttle`, every `package_costs` element has only the keys `baseline`, `package` and `tier`.
   - The four shuttle packages have only a `tier: 2` baseline (`processes` 82 for `claudeengine`, 26 for `codexengine`), with no `tier1` row and no newest cost.
   - `lym gate report --help` says `package_costs` gives "each Go test package's baseline per tier inside a hub, its stated rises and its newest cost". `PATTERN-test-speed.md` ("A package holds to its cost baseline") says a baseline is set or lowered only by a passing `finalize` call and the change's landing.
   - So the run's own whole-package tier1 calls, before and after, do not show up in that reader. D7 and the Constraints snapshot ("latest `tier1` row") describe a row that does not exist; the snapshot's 82 and 26 are tier2 baselines.
   - The D5 criterion "each package's `tier1` process count from D7's after figure is not above its before figure" would compare two reads of the same hub baseline.
   - Fix: name a reader that reports the run's own measured tier1 counts per package, and pin it with the command and the output it gave. Otherwise state the figures as tier2 baselines and say which call sets them.

2. **MEDIUM, design, D7: the "before" call can be carried instead of run.**
   - The before figures come from a whole-package tier1 call over the unchanged packages. `lym gate test --help` documents `--no-carry` as "run every tier of the call even where its last green run covers the unchanged tree", so without it the default call may carry an earlier pass.
   - A carried call measures nothing. D7 does not require `--no-carry`, and no criterion asks for evidence that the tests ran, such as a fresh cost line or test count in the call's record.
   - Fix: make the before call (and the after call) run with `--no-carry`, and have the change description cite evidence that the tier ran: test counts from `lym gate report`'s `calls`, plus a fresh cost.

3. **MEDIUM, design, D4: "fold into the standing `fakeEngine`, set by options for … capabilities" cannot work in Go.**
   - Production code chooses its branch by Go type assertion on the engine (`crashresume.go:31,111`, `carryover.go:70`, `hold.go:161,335`, `dialog.go:52-53`, `interruptguard.go:34,70-72,164,184`, `await.go:77`, `accountrelaunch.go:58-59,155`, `loadturn.go:302,333,372`, `loginrestart.go:68`).
   - The fakes rely on this: `fakes_test.go:540-545` says the opt-in `resumeFakeEngine` exists "so the plain fake keeps satisfying Engine alone", and `pickerOnlyEngine` (`fakes_test.go:1129`) exists to be a picker reader without being a `SessionCycler`.
   - An option cannot remove a method. One `fakeEngine` carrying every capability makes each `!ok` branch unreachable, which silently changes what the kept tests reach.
   - So capability wrapper types must stay. The D4 bullet would then have to read "no test file outside the rig declares …"; as written, it forbids any engine type outside `fakeEngine`.
   - Fix: D4 keeps one wrapper type per capability set in the rig file, and its criterion allows those types there.

4. **LOW, consistency, D2 and the D2 review criterion: a file a move takes under the cap gets its ratchet entry removed, not lowered.**
   - `cmd/lym/filelength_test.go:81` fails with "within the %d-line cap; remove its ratchet entry". Line 85 handles a file still over the cap with "lower the entry".
   - `send.go` is listed at 1037 (`filelength_test.go:51`), so a move of 37 or more lines out of it puts it under the cap. D2 and its criterion only say the entry "is lowered to its new length".
   - Fix: say the entry is lowered, or removed once the file is within the cap.

**Tool calls**

1. grep across the repository for shuttle test-file and test-function names outside the package, and for test-file references in the three enforcement tests: to find outside readers of what D6 deletes, which my context did not hold.
2. `shuttle-reed.md` header and rows naming the root fakes, plus the shrink branches of `filelength_test.go`: to check D8's inventory path and the ratchet's handling of a file that drops under the cap, which my context showed only as entries.
3. `lym gate test --help`, grepped for carry and cost: to check whether D7's before call can be carried, which my context did not show.

I created no throwaway repository.
