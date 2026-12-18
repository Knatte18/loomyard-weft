---
round: 1
focus:
  - "internal/dobbyengine/scope.go, internal/beamcli/dobbyscope.go, internal/proc/processscope_linux.go and processscope_windows.go: does the dobby always end up in its own memory scope with a sized cap, whether started from the orch's pane or a host shell, and is the non-Linux and scope-unavailable path handled?"
  - "internal/orchengine/dobbywatch.go and internal/orchcli/dobbywatch.go with watch.go: does the orch watcher notice a gone prime dobby within minutes, then restart it or mail the orch once, with no repeat mails and no restart of a dobby that was stopped on purpose?"
  - "internal/dobbyengine/loop.go and state.go: does the dobby's log record why the previous one ended, such as an OOM kill in its scope, only when lym can know it, and does state handling stay correct on a clean stop?"
  - "pattern/PATTERN-daemon-wakeups.md against the new watcher check: does the change follow the declared pattern, and was the pattern's own text updated where the change requires it?"
  - "Tests (orchengine/dobbywatch_test.go, dobbyengine/loop_test.go, configreg_test.go, config_test.go): do they still check what they say, and do they cover the restart, mail-once and OOM-reason paths without redundant cases?"
  - "New config key (keynames.go, config.go, template.yaml): is it registered consistently across all three, with doc.go files updated to match?"
---

Seed focus drawn from the Goal section of the decision record, which has no Scope, Decisions or Acceptance sections. The three Idea bullets map to the first three entries.
