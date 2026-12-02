---
round: 2
focus:
  - "Trace a legacy account number from 1 to 26 (for example `2`) from `internal/dobbyengine/config.go` `checkTaskSetting` through `internal/shuttleengine/claudeengine/accountrow.go` `resolveSetting`, `decideRow` and `accountRow.usable`, to a launch on a hub whose `claude.account_letters` lists only `A`: does every launch read it as the letter at that position and count it as listed, and does a held worktree row stay usable at the next launch?"
  - "In `internal/shuttleengine/claudeengine/accountletters.go` `refuseWorktreeAccountLetters`, does a hub worktree's own `claude.yaml` holding the `account_letters` key with any value, an empty list included, get refused, given that a higher config layer's list replaces the lower one whole?"
  - "Is the name of the claude config module and the spelling of the value `auto` each declared once, as one named constant, across `internal/beamsetting/beamsetting.go`, `internal/shuttleengine/claudeengine/keynames.go` and `internal/shuttleengine/claudeengine/config.go`, with every other site referencing it?"
  - "Does a test reach the hub-wide list-write refusal through the board read and the `beam.yaml` reads in `internal/hubgeom` (`namedAccountLetters` and `checkAccountLetterList`), and not only the pure comparison?"
---

The focus lists where the first review's gating findings sat, so the second review checks the changed text there.
