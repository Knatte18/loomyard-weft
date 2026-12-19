```yaml
lens: fix-claims
outcome: reported
```

I checked the claims the fix added or rewrote against the code at HEAD. Most hold; I found two LOW problems and nothing BLOCKING or MEDIUM.

**Findings**

1. LOW — D2's per-extraction list, the line "`shellOptionArgvs`: family 4's test, over the server config pins".
   The line names the wrong path. `shellOptionArgvs` returns "the two session-scoped pins that make tmux start a pane's shell without the login flag" (`internal/reedengine/windowsize.go:28`). Its only production caller is `pinGeometryOptionsLocked` (`windowsize.go:83`, `:115`), which is the window-geometry pinning path, not a server-config path. The pins are session-scoped, so they are no server-wide config pin either. Family 4 is still defensible, since `serverconfig_integration_test.go` uses the function, but "over the server config pins" misstates the verb path that runs it.

2. LOW — D2's per-extraction list, the line "`statusFormatPinArgvs`: family 3's test, over the bar and bindings boot".
   This leaves out a caller. `statusFormatPinArgvs` has two production callers: `bindings.go:292` and `pinGeometryOptionsLocked` (`windowsize.go:84`). The second path, geometry pinning, is not named, so the list does not pin that call sequence.

**Claims that hold**

- The down verb's tier0 test uses `fakeStrandOps` (`internal/reedcli/down_test.go:31`, `:120`).
- `ensureShellWindowLocked` runs `planShellWindowFix` (`windoworder.go:236`).
- The test `TestEndPairProcesses` exists (`endpairprocesses_integration_test.go:24`).
- `TestSmokeCrashRecovery` makes no `llmkit` call. The file does import `llmkit`, but only `TestSmokeClaudeResumeRecallsCodeword` uses it (`smoke_resume_test.go:17`, `:204`). The record's wording, "it holds no `llmkit` call", is correct, and so is the support log's. The review's claim that the file "imports no llmkit" was false, but the fix did not repeat it.
- The other claims check out against code already read this session:
  - the D8 stamps;
  - the `-g` and `-s` writes D4 lists;
  - the `pruneWindowGroups` callers;
  - the reach of the `tmuxrec` scenarios;
  - the `cwdmutation` subject-set entry;
  - what the engine reap tests assert.

I created no throwaway repositories.

Further tool calls:
- One Bash grep across `down_test.go`, `windoworder.go`, `endpairprocesses_integration_test.go`, `smoke_resume_test.go` and the production callers of the two argv functions. My context held none of these facts: the down test's tier and fixture use, the caller of `planShellWindowFix`, the `TestEndPairProcesses` name, where `llmkit` is used, and the argv functions' callers.
