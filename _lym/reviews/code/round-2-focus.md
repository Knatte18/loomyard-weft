---
round: 2
focus:
  - "Per-caller gate wait records (commits ae331e89b and a1c7cfd5c, internal/gatecli, detachfront.go and detachspans.go#CallWaitsIn): does each caller's wait, whether it started a run, joined one or used --wait, count for that caller's strand alone, with a sound end when the call never returns, and what follows when writing the record fails?"
  - "Gate fixer sessions (internal/gatecli/cardfixer.go#newStrandRig and internal/gatefixer/await.go): do both the runner's deadline and the fixer await's own deadline treat the fixer session's gate waits as the answer key asks, without double-counting time that overlaps a usage-limit wait?"
  - "Tests for the wiring (internal/gatecli, internal/loomcli, internal/webstercli): would a test fail if the front stopped recording the caller's strand under the directory CallWaitsIn reads, or if a runner lost its SetGateWaits call?"
  - "Change description (_lym/landing/summary.md): do its claims about which sessions' waits are excluded, its stated bounds and its Merge danger section match the code in git diff 6233971e81af10e2ef0089342732b1d515c683aa..HEAD?"
---
