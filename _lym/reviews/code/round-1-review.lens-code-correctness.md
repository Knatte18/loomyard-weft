```yaml
lens: code-correctness
outcome: reported
```

I reviewed the diff's added and changed code for correctness, tracing one concrete input through each path. No findings.

- **`loadedCapFor(t, brokerWriterRole)` in the git-shim test:** correct. It writes `keep_warm_cap_roles.darn` = `30s` through `setConfig`, into the same layer that holds `keep_warm_cap` = `5s`. Dotted keys are supported (`internal/yamlengine/set.go:903`).
  - The pane exports `LYM_STRAND_NAME` (`internal/reedengine/panebin.go:48`). `startTented`'s `env` prefix keeps it.
  - `agentname.Parse` reads `shortname:tented:darn`, so the role is `darn`.
  - `GitBroker` → `KeepWarm` → `keepWarmCapFor("darn")` gives 30s (`internal/creelcli/brokerdial.go:44`, `internal/shuttleengine/claudeengine/command.go:258`).
  - `ValidateKeepWarm` accepts 30s. It is at least the stamped 5s floor (`checkKeepWarmCap`, command.go:240-248) and below `longKeepWarmCap`.
- **`loadedCapFor(t, brokerWriterRole, websterengine.MerriamStrandRole)` in the merge test:** correct.
  - The writer's gated merge steps use the join cap from `KeepWarm(spec.Dirs, LYM_STRAND_NAME)`, which is now 30s (`internal/shuttleengines/access.go:76`). The broker client's deadline is also 30s.
  - Master's strand has role `webster` and resolves to 30s for its `webster reset` gated calls.
  - The task pair `beam-merge-in` is added after `setConfig`, the same order as the existing 5s cap, so both caps reach it the same way.
- **`other` and `bystander` code-fix strands with `LYM_STRAND_NAME=`:** correct, behaviour unchanged. `agentname.Parse("")` fails, so the fallback `DefaultAwaitCap` of 250s applies, with or without the diff (`internal/shuttleengine/await.go:17`). The broker refuses these calls on identity without waiting out a cap.
- **`loadedCapFor` with zero roles:** no caller does this, so I traced nothing.
- **`brokerCallWindow = 3*brokerLoadedCap + 30s` = 120s:** the arithmetic is correct. The longest chain in these tests is a hook's stage plus a commit, each up to 30s, plus the tent's start, which fits in 120s. The broker test's 5s waits end far inside the window, and `awaitFile` returns as soon as the call ends, so a passing run is no slower.
- **`brokerWriterRole` replacing the literal `"darn"`:** same value, behaviour unchanged.
- **Subtests that wait out a cap in the two changed tests:** none exists. No subtest depends on a 5s timeout, so none changes meaning under the 30s cap.

Tool calls:
- Read `longKeepWarmCap`, `keepWarmFloor`, `checkKeepWarmCap`, `agentname.Format`/`Parse` and the prompt-cache TTL config fields, to confirm a 30s role cap passes validation and that the role parses out of the strand name. My context had only the call sites, not these definitions.

I created no throwaway repositories.
