---
round: 2
focus:
  - "Kernel OOM kill at a cap carried from the verb's own cgroup (a tier or build with no memory_mb of its own): follow it from internal/proc/memorycap_linux.go through runTiedChild in internal/gatecli/child.go into runInvocations (tierrun.go) and runBuild (build.go). Who is told, what is logged, is the tier rerun, and which test pins the outcome? Note that reed's OOM watch (internal/reedcli/oomnotice.go) reads only lym-pane-* cgroups."
  - "scopeStartRefusal, reached from runInvocations and runBuild: does a test reach it on both routes and assert its text and way forward, per PATTERN-refusal-way-forward?"
  - "runScopedPlatform in internal/proc/memorycap_linux.go when the scope fails to start: in which cases is the command refused and in which run in place, including a verb whose own cgroup sets no memory.max, and do the docs of RunScopedVia and internal/gatecli/doc.go state the same rule as the code?"
  - "Limits carried into the new scope: compare memory.max and swap in the scope with those of the cgroup the verb leaves, both in a reed pane and in another cgroup that allows swap."
  - "Which scopes get CPUWeight=1: check every caller of the scope arguments, RunMemoryCapped and the probe included, against the board entry, and check that the proc docs agree."
  - "Comments, docs and refusal text added or changed over the whole range, in internal/gatecli, internal/gateslot and internal/proc: is each config key written in full as PATTERN-config-key-names requires, and does any of them still call a tier with no memory_mb uncapped?"
---

The round count and the targets are this round's open concerns; the review range stays the whole range the rubric defines.
