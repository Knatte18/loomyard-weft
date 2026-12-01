---
round: 2
focus:
  - "internal/gatecli/farmattempt.go#farmEnv: does every entry the gate sets for the call (hub env module entries, build-server-off entries, the tier's entries such as LYM_TEST_TIER and GOMAXPROCS, the GOFLAGS rewrite) reach the farm even when the session holds an equal entry, and does the last entry of a name win as it does for the local run?"
  - "internal/farmserve/runner_integration_linux_test.go#TestRunnerMode: under a gate shell whose hard core limit is 0, does each row still check what its name states, and does a row skip with a named prerequisite where it cannot?"
  - "internal/farmserve/testdata/seccompprobe/main.go and its row: does the prlimit64-with-old row fail when the filter's RLIMIT_CORE rule is removed, on a host whose hard core limit is 0 and on one where it is at least 1?"
  - "internal/farmserve/serve.go#prepareRAMRoot: on every path that returns no RAM root, does the server's log stay on the console, and does the log file open only for a root the server keeps?"
  - "internal/farmserve/sandbox_linux.go#LimitCoreDumps: is RLIMIT_CORE 1 for the server, the runner and its tree the only outcome that reports success, as the Goal and D11 state, and does an error from Setrlimit survive every path?"
---

Round 1 left a BLOCKING caller-env finding and several test-strength findings at MEDIUM.
Each entry names a site and a question; the reviewer reads the diff as it stands.
