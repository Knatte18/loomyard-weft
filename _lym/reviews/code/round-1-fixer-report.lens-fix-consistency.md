```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the fixer's change set agrees with the code and docs around it (fix-consistency lens).

No findings.

- **F1 (`arm.js`):** the comments on `holder` and `fresh` still agree with the new `known` condition. The holder is "the window that holds the focus apart from the new ones", and a new Konsole window outside `known` is one of the new ones. No other file describes the focus holder.
- **F2:** `parentwait.go` was named only in `cmd/lym/daemonwakeups_test.go` and `pattern/PATTERN-daemon-wakeups.md`, and both entries are gone. No other text mentions the parent window's place wait.
- **F3:** the file header and the doc comment of `TestAttach_RealTmux` now name `ClientPIDs`, and each comment line matches one of the three `assertAttached` calls. No other doc says `ClientPIDs` is untested.
- **F4:** none of the three dropped row names appears anywhere else. The kept rows still match the test's doc comment.

No throwaway repository created.

Tool calls:
1. Grepped Go, Markdown and JS files for other mentions of the focus holder, the dropped row names and the parent wait. My context did not show the rest of the repository.
2. Grepped for `ClientPIDs` and `client_pid`, to find any doc or test describing the listing outside the changed files.
