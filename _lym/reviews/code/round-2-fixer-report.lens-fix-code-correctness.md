```yaml
lens: fix-code-correctness
outcome: reported
```

Task: I checked the correctness of the code, tests and recorded facts that the F1 and F4 fixes changed.

**MEDIUM: `testdata/corpus/hook-capture/case.yaml`, `registry_after_session_start_startup`, `registry_after_exit`, `registry_after_kill`.** The new text says no registry entry names the session, but the reading looked in the wrong directory.
- `registryEntries` (`internal/shuttlecli/smoke_turns_test.go:550-563`) globs only `<home>/.claude/sessions/*.json`, and returns `none` when nothing there matches.
- This run's Claude used the config directory `/home/knatte/.claude-account2`, as every `transcript_path` in the kept `events.jsonl` shows.
- So the three `none` readings say nothing about whether an entry existed.
- The text they replaced recorded a real entry at startup (pid, `procStart`, status `busy`), and "No entry names the session, since Claude removes it" after `/exit`.
- The three keys should say the registry was not read in this run, because the run used another config directory than the one the reading searches.

No other findings. Both new rows of `TestRecordAskEnd_EndsTheCapturedAsks` find their recorded call-end line, and both failed with the code they cover broken.

No throwaway repository was created.

Tool calls:
- One `grep` of `registryEntries` in `smoke_turns_test.go`: my context held the test that calls it, but not its body.
