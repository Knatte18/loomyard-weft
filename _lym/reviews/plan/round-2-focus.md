---
round: 2
focus:
  - "In `_lym/plan/06-lymfarm-runner-mode.md`, `07-farmserve-runs.md` and `11-gatecli-farm-attempt.md`: trace one farm command's whole environment from the caller to the shell and settle which value each of HOME, PATH, GOCACHE, GOMODCACHE, the run marker, XDG_RUNTIME_DIR and DBUS_SESSION_BUS_ADDRESS has, whether the build caches survive from one run to the next, and whether the process cap and the no-scope-starter claim still hold."
  - "In cards 6 and 7 and `internal/proc/tied_linux.go`: for a cancelled, lost and overdue run, settle which processes are ended before the run directory is removed and the slots are freed, and whether a named test row reaches the server's kill path with inputs that card 6's own timeout does not end first."
  - "In card 7: settle whether any frame receiver on the held connection can block other runs' lease, start and cancel frames, and what a caller's tar stream can write outside the run's tree, symlink entries included."
  - "In cards 1, 4, 11 and 12 against `internal/gatecli/tierrun.go` and `run.go`: compare a local attempt with a farm attempt step by step (memory cap, timeout and cut prebuild, printed and logged lines, lease release, records) and settle what the farm path skips or reports differently, and where the caller's deadline starts counting."
  - "In cards 8, 9 and 12 and `internal/gatecli/pair.go`: for each way a live listener is ended or drained (config off, address change, token change) and each lease state (waiting, granted without a run, running), settle what the client receives and whether the drain is bounded."
  - "In card 6 and `internal/gatecli/run.go` (`runTest`, `resolveHub`, `loadGate`): settle whether what the plan and the decision record say about a nested `lym gate test` on the farm matches what the code does in a tree outside any hub."
  - "For every test row the plan adds or changes in cards 6, 7, 11 and 12: settle whether its inputs reach the asserted outcome, whether it follows `PATTERN-test-isolation` and `PATTERN-test-speed` as the plan leaves them (including any rule text the plan amends), and whether the plan's tier0 estimates still fit the budget."
---

The entries follow the areas where this round's changes to the plan are likely to add new text.
