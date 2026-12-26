```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals carried out as written (F1, F4).

**Findings**

1. **MEDIUM**: `testdata/corpus/hook-capture/case.yaml`, keys `registry_after_session_start_startup`, `registry_after_exit` and `registry_after_kill`. The new notes record a test artefact as Claude's behaviour.
   - F1's proposal said to take the case notes from the new run. The run's readings said `none` all three times.
   - `registryEntries` (`internal/shuttlecli/smoke_turns_test.go:548-565`) globs only `$HOME/.claude/sessions/*.json`.
   - The recorded session ran under `~/.claude-account2`, as the unscrubbed `transcript_path` showed, and that directory has its own `sessions/*.json`. The reading therefore looked in the wrong directory.
   - "The reading found no entry that names the session" and "No entry names the session" now read as if Claude 2.1.358 registers nothing. They replace the earlier observation of a populated entry at startup (`1066564.json` with pid, procStart, kind and status), which is lost.
   - I did not check whether the entry existed under the account directory during the run, and it cannot be recovered now.
   - A fix within the surface: state in the three notes that the reading looked only under `~/.claude/sessions` while the session used another config directory, so `none` says nothing about the registry. The 2.1.296 observation can be kept, labelled with its version.

F4: no finding. The new `doc.go` text matches what `RecordAskEnd` does.

Outside my lens: the row `batch_of_a_denied_call_ends_every_ask` cuts the events at the second permission request, where the first ask has no recorded end. It may therefore not depend on the denied call's ask.

Throwaway repositories: none created.

Tool call: one Bash call that read `registryEntries` and listed the two `sessions` directories, because my context held neither.
