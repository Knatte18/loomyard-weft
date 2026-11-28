---
round: 2
focus:
  - "internal/kwinplace/retile.go, planRetile: for every window that is gathered to move but ends up not moved (such as one trimmed because its home has no zone left), does the grid of the desktop it sits on still hold it, including when trimming one home lowers the room of another?"
  - "internal/kwinplace/retile.go, Retile: when one desktop's apply fails, what state are the windows in that were due to move from or to it, including a window that another desktop's grid left out, and does the report match that state?"
  - "internal/kwinplace/retile.go, Retile: are the retiled list and each recorded LastDesktop taken from what the apply report says landed, including for a window that closed or was kept off its target?"
  - "internal/kwinplace/retile.go, Retile, and internal/reedcli/retile.go: when the context ends after some desktops were applied, what is recorded, what does the verb print, and does Retile's doc comment say the same?"
  - "internal/reedcli/retile.go, internal/reedcli/cli.go and internal/reedcli tests: what pins the prime's mode lookup over the empty slug, the outside-a-hub refusal and the pre-run skip, and is the verb name written in one place?"
  - "internal/kwinplace/retile_test.go and contract_test.go: do tests added or changed for the retile fail when the behaviour they name is removed, including a member on another output, an entry that has taken a newer window, and an apply that moves several windows?"
---
