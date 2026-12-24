---
round: 1
focus:
  - "The join of an awaiting WSL machine (`internal/peercli/join.go`: `runJoin`, `awaitsWindowsScript`, `finishJoin`): trace each role shape (farm, send, trust-orch, own-user, a rejoin of an already joined machine, the SSH path) from the one yes to a serving peer service. Does anything still need a second join or another hand step, and does `readyMachine` with `scriptsOnly` write the script the recorded role needs?"
  - "A machine that joined before and reads as awaiting: what becomes of a peer service already running with the old role when `finishJoin` restarts nothing, and does the reported `next` text stay true then?"
  - "Every error `namedFound` can return while `awaiting` is true: is each one really a name that this machine cannot bind yet, or can another refusal be swallowed into `runJoinNamingUnread`? Settle the matching wrapping in `planSSHJoin` too."
  - "The release key and the question text of an awaiting join: what the operator is shown and asked to accept when no machine was asked, and whether the code does what `docs/gate-farm.md` says about pinning later."
  - "The `.wslconfig` PowerShell line in `lymnet/peerengine/windowssetup.go`: walk it for memory unset, set below, at and above the target, unreadable (bytes, trailing comment, empty value), and placed outside `[wsl2]`. Check its quoting under cmd and PowerShell, and that the named goal of keeping the operator's value holds."
  - "The Windows scripts changed: does the repository's rule for `WindowsSetupRevision` (or another record that tells an old script from a new one) ask for a change here, and what does a machine that ran the earlier script get?"
  - "The new final `peer start` step of the feed script: what it does in a distribution that has not joined, after a failed earlier step, and what its ending message tells the operator then."
  - "`MissingFarmStep` and its caller in `cmd/lym/farmwatch.go`: is the step it words the one `lym peer start` or the join would actually need next, for each machine the view runs on (farm window, non-window view, send-only, own-user, WSL session with no distribution name, outside WSL)? Is the 'No setup step is missing' line true whenever it shows?"
  - "Call sites and texts that still describe the old two-join flow or the old memory raise: help texts, refusals, `next` strings, doc comments, `docs/`, the PATTERN files."
  - "Tests: does the rewritten join test and the script assertions still check what the replaced ones checked (stale revision, no start, no question), and are the new branches (SSH awaiting, unread name over SSH, `MissingFarmStep` states, memory cases) covered by a test that would fail without them?"
  - "The `Root-Cause:` line and commit message of c391477ae against the diff: does the fix address each of the three causes it names?"
---

The run has no plan, and the decision record holds only the goal: one join records the role, the farm window names the missing step, and the setup script keeps an operator-set memory value.
The review covers one commit across `internal/peercli`, `lymnet/peerengine`, `lymnet/farmserve`, `cmd/lym/farmwatch.go`, `docs/gate-farm.md` and `pattern/PATTERN-peer-join.md`.
