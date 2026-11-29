---
round: 2
focus:
  - "Unbounded waits: does the stage reporter's ticker in internal/loomcli/validateprogress.go agree with PATTERN-daemon-wakeups, both in the unboundedWaitFiles list of cmd/lym/daemonwakeups_test.go and in pattern/PATTERN-daemon-wakeups.md?"
  - "Reporter tests: in internal/loomcli/validateprogress_test.go, are the line written after the quiet period, the repeat line, the elapsed field and the silence after the end function returns each pinned, without a fixed sleep or a race?"
  - "Production wiring: does any test fail if wireLightweight in internal/loomcli/wiring.go stops giving the shipped validate-plan verb its reporter, and does stdout stay the envelope alone?"
  - "Slot wait: in acquireSlot in internal/planglyph/typesload.go, does each error from the slot acquire read as what happened, and do the stage names in internal/planglyph and internal/loomshed/plancontext.go describe the work running under them, subprocess waits included?"
  - "Change description: does the Blast radius line under ## Merge danger in _lym/landing/summary.md cover every caller the slot-wait bound reaches, the plan gates wired in internal/loomcli/wiring.go and internal/webstercli/wiring.go included?"
---
